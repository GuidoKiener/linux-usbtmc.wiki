Welcome to the linux-usbtmc wiki!

# TODO Liste
* mutex_lock_interruptible(..) instead of mutex_lock(..)?
* tips to detect memory leaks of flying urbs?
* Detection of ZLP (Zero length packages) possible?
* suspend/resume: How do we deal with current IO traffic?
* TODO: assign POLLPRI to SRQ, and assign POLLIN|POLLRDNORM to normal read data!! Can we exchange the event flags and break existing applications?
* How shall we deal with subsequent asynchronous calls (usbtmc_generic_write/read)?
* Implementation of usbtmc_flush to discard current flying urbs. The function flush is not the correct I/O function for this purpose here.
