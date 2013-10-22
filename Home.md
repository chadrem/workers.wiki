Notes:

* *Modrails (Phusion Passenger)*: I had to disable the smart spawning mode to get the Workers gem to function inside of a Rails app.  I suspect this has something to do with with threads getting reused after a fork().  Further investigation will be required to fully understand the problem.  For now I recommend using the direct spawning mode instead of the smart spawning mode.