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
# 3. Discourse
# 4. Reflections
