# 0. Perplexity
### Upon the first read, I'm not really sure on a couple things:

**What part of the dispatcher are we working on?**  
Just from the first look I'm not too sure on what actual part of the dispatcher we are on. I am assuming this is a full FIFO Dispatcher implementation,
so what piece are we working with mainly the generator, queue, etc.  

**What has the Jr SWE already implemented?**  
Looking at the `solution.rs` file and reading the `README.md` for the first time, I can already tell there are a few things different from the implementation I've seen of a FIFO Dispatcher compared to the one shown in `solution.rs` currently. I believe the Jr SWE hasn't implemented all pieces of the dispatcher
correctly as some of the issues they say should be handled by the pieces already done. 

# 1. Comprehension
### Context
A client has commissioned us to write the dispatch policy for their job-processing service. They have already created a majority of the FIFO dispatcher they only need us to write
the policy/job manager for it. I'll be using this website: https://satzhan.github.io/rustprogramming/Module8Concurrency/fifo_rust_dispatcher_lesson.html#channel, as reference of a correct implementation of a FIFO Dispatcher.

### Problem  
Our slightly idiotic Jr SWE implemented the FIFO Dispatcher wrong. The clients have complained repeatedly to him on the issues his implementation has, and he has refused their complaints(he probably got fired). Using the website as reference, the Jr SWE should've allowed jobs to cut in line if they meet the budget requirements, he did not lock the jobs properly to allow each job to run at the same time, he did the computation for budget wrong, and he does not stop the job manager properly.

### Constraints  
There are 1000 jobs per run, about 70% are IO(cost of 10), about 30% are CPU(cost of 35), a budget of 100 units, 8 workers, random durations per job with a mean of 200ms,
and random arrivals of jobs with a mean of 20ms.

# 2. Engagement
## We'll engage with each individual issue, starting with the most important
## Cycle 1
### Attempt: fix: computation of budget
The underlying problem is the fact that the budget is caluclated when a job starts and not when a job is reserved. It should be the opposite if our Jr SWE had some sense.
### Consultation  
There was no consultation really needed as the fix was pretty simple
### Implemtation  
- cut `c.cpu_reserved += t.cpu_cost;` from `on_start()` and pasted in `on_dispatch()` in `solution.rs`
- removed `.min()` from `budget: 100 - c.cpu_reserved` in `free_cap()` in `solution.rs`
- tests related to budget now pass as expected

## Cycle 2
### Attempt: fix: locking with jobs
I knew the underlying problem was in the locking for the jobs and would be in `run_worker()` in `solution.rs`, but I could not point out the exact line.
### Consultation  
I refered to the website mentioned previously and found section 5. I realized the `while let Ok(x) = rc.lock().unwrap().rcv()`, creates a temporary lock throughout the whole loop. We just have to loop and lock inside instead of outside.
### Implemtation
- replaced `while let Ok(x) = rc.lock().unwrap().rcv()` with just a simple `loop{}`
- copy and pasted `next = {}` from the reference website in section 5
- tested and jobs now run at the same time

## Cycle 3
### Attempt: fix: early quit time
The problem should be an easy fix, we just need to check if all jobs are completed.
### Consultation  
No consultation was needed as this was a very easy fix
### Implemtation  
- in `should_stop()` changed return to `e && (z && d)`
- tested and failed as two tests now don't stop.

## Cycle 4
### Attempt: fix: early quit time pt 2.
The problem was not as easy of a fix as I thought.
### Consultation  
Copy and pasted the snippet of `should_stop()` into Claude and realized how dumb I was as if producer is done and queue is empty than there should be no more jobs remaining. Wich means `d` is just an unnecessary variable. 
### Implemtation  
- in `should_stop()` removed `d` and changed return do `e && z`
- tests now all pass succesfully

## Cycle 5
### Attempt: feat: allow skip ahead  
This is not a problem, but a feature for better run time that is referenced in the website. To add this feature all that needs to be done is change the checking in `Policy()` in `solution.rs` specifically for `pop()`.
### Consultation
The referenced website is not exactly similar as were the previous attempts, so I consulted with AI on specifically how to iterate through `q` and then return a matching job.
### Implemtation
- in `pop()` replaced both if statements with  `let i = self.q.iter().position(|job| f.fits(job))?;` to return the position of the job that fits
- `pop()` now returns `self.q.remove()`
- there wasn't any real improvements to the speed

## Cycle 6
### Attempt: fix: peak cpu
After moving the budget to `on_dispatch()` in Cycle 1, I left the `peak_cpu` check behind in `on_start()`. Since `cpu_reserved` now goes up when a job is dispatched, the peak should be recorded right there and not later when the job starts.
### Consultation
While reading through my peers' code for Discourse, I noticed they update `peak_cpu` in `on_dispatch()`. If a job finishes between a dispatch and a start, my version could miss the actual peak and report a lower number than what really happened.
### Implemtation
- cut the `peak_cpu` check from `on_start()` and pasted it in `on_dispatch()`
- `on_start()` now only does `c.started += 1;`
- tested and all tests still pass
  
# 3. Discourse
<span style="color: #BF77F6;">**Elyssa Guajardo:** </span>

Elyssas' fork that leads to her CYCLES.md:
[https://github.com/legallyadopted/rust_concurrency_final/blob/main/CYCLES.md
](https://github.com/elyssaguajardo/rust_concurrency_final/blob/main/CYCLES.md)
<span style="color: purple;">**Feedback:**</span>

Elyssas' step two is really interesting to follow. You can tell her exact thought process through the cycles which is really nice to see. The problems we fixed were the same, but we differed in little ways. She had more in mind when it comes to safety and bounds checking such as with the budget calculation. They also have me fixing an issue with peak_cpu currently as I didn't realize that now that budget is changed on_dispatch, on_start would no longer accurately track peak_cpu. I also really enjoyed the structure of her CYCLES.md and took *slight* inspiration from it for this current step.

<hr style="border: 0; border-top: 2px solid #3e2244; width: 95%; margin: 20px auto;">


<span style="color: #77b2f6;">**Armando Sanchez:**</span>

Armando's fork that leads to his CYCLES.md:        
https://github.com/mxndo-man/rust_concurrency_final/blob/main/CYCLES.md 

<span style="color: blue;">**Feedback:**</span>

I really liked how in depth Armando’s step 2 is. I noticed some differences and questions that are answered in his code which I didn't in mine. With skip ahead, cycle 5 should've seen clear improvement rather than the little I saw. In his pop function, if a job has waited too long then the pop returns none. I assume this means a backlog of CPU jobs won't develop towards the end of the run. He also correctly put peak_cpu in on_start like Elyssa.

# 4. Reflections
I learned a little bit from this project. Mainly, I came in with quite a few wrong assumptions. For starters, I spent quite a while looking at every file intimidated by the scope of the project made, but whenever I abstracted the code to just the ideas it became a lot easier. Using the reference website really helped in understanding the idea, and understanding what parts of `solution.rs` related to the abstract idea of a FIFO Dispatcher. I assumed the problems would be very complex to deal with, but the reference website paired with the complaints made by the clients allowed me to go through the cycles relatively quickly.  
  
Then I assumed it would be easy, yet Cycle 3 and 4 humbled me quite a bit. I again assumed `d` was just something I didn't understand, so I was afraid to change it in a drastic way. Though, reading the comments of what `z` and `e` are in `should_stop()` made me realize the crux of the problem. I also assumed Cycle 5 would do more to improve the runtime. I should've thought a little more about it though as if you average out the budget per job you'll get roughly 0.7 * 10 + 0.3 * 35 = 17.5, and given that we have 8 workers with only a 100 budget it's more often than not that our workers would not all be used anyways. 
