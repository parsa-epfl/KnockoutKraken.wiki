This guide shows our different methods to built the path 

***

Methodology:
1. Create a small unit test to confirm the base functionality of the system-calls  
2. If the unit test fails, run in debug mode to find the point of divergence
3. Fix one by one till the full system call passes



System call | Status | Which test? | Why is it not working? | Expected fix
-|-|-|-|-
| To run with DevteroFlex attached |
||
fork              | Work | fork.c, loader.c | | Make sure add a copy on write to strengthen it
exec              | Doesn't work | loader.c | Verify that exec is the loader.c failure | We are running in debug mode and fixing one by one the divergent points
||
| Used by SPEC |
||
openat          | Works | test_fopen.c
access          | 
read            | Works | test_fread.c, test_fread_buffer.c
write           | Doesn't Work | puts.c
close           | Works | test_fclose.c
pread64         |
newfstatat      | Doesn't Work | puts.c
mmap            | Works | test_mmap_strong.c, test_memsvc_segfault.c | | 
mremap          | Works | test_mmap.c, test_memsvc_segfault.c        | | 
mprotect        | Works | test_mmap.c, test_memsvc_segfault.c        | | 
munmap          | Works | test_mmap_strong.c, test_memsvc_segfault.c | | 
brk             | Works | puts.c, fopen.c
set_tid_address | |
arch_prctl      | |
set_robust_list | |
exit_group      | |
rseq            | |
prlimit64       | |
getrandom       | Doesn't Work | puts.c | Verify this makes sense
rt_sigaction()  | | test_memsvc_segfault.c
| Extra |
||
clock_nanosleep() | Doesn't work | sleep.c
getpid()          | Works | getpid


Errors due to the MMU design:
1. 
2. 
3. 

Known errors due to QEMU:
1. Sleep
2. icount
3. 

Running in the actual FPGA:

1. Why was the problem faces that led us to this chain of events
2. How long has it been since I started doing this operation
3. How long will it take me

Benchmarking the system:

Forecast of how long it's going to take to finish the errors to execute SPEC