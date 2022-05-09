This guide shows our different methods to built the path 

***

Methodology:
1. Create a small unit test with system call  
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
write           | Doesn't Work | puts.c |
close           | Works | test_fclose.c
pread64         |
newfstatat      | Doesn't Work | puts.c | see puts.c write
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
getrandom       | | |
rt_sigaction()  | | test_memsvc_segfault.c
| Extra |
||
clock_nanosleep() | Doesn't work | sleep.c
getpid()          | Works | getpid

***

Known errors in MMU design:
- Page Table set fetched from DRAM that leads to set duplication [#52](https://github.com/parsa-epfl/KnockoutKraken/issues/52)

***

Known errors due to QEMU:
- sleep fails in singlestepping [#35](https://github.com/parsa-epfl/KnockoutKraken/issues/35)
- managing when the CPU sleeps (EXCP_HALTED) flag on transplants [#36](https://github.com/parsa-epfl/KnockoutKraken/issues/36)
- icount leads to IRQ's which fails in Debug mode

***

Running in the actual FPGA:
1. We see divergence between simulation and FPGA
2. Only difference is AXI interconnect, as rest is a blackbox
3. We brought up the AWS simulation infrastructure to pinpoint the error (1rst April - 17th April)
4. The AWS simulation showed us that operation ordering can come up in different order
=>
Sending the Translation to the MMU and informing the MMU that the transaction is available can be executed in the wrong order

Fix: Disassociate AXIL-AXI order assumption by using AXI protocol and introducing polling registers
1. Fix transplants unit - (20th April - 25th April)
2. Fix MMU - (27th April - 12th May)

1. Why was the problem faces that led us to this chain of events
2. How long has it been since I started doing this operation
3. How long will it take me

***

Benchmarking the system, we want to check the latencies and throughput into:


***

Forecast of how long it's going to take to finish the errors to execute SPEC:
