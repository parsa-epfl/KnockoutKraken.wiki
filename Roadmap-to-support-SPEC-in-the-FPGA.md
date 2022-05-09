This guide shows our different methods to be able to run SPEC in the FPGA.
As SPEC mostly consists of User-mode code, we run the system-calls in QEMU.

Even though QEMU executes the system-call, it can have impacts on the FPGA.

For e.g.: changes to page permissions, page flushes, synchronising pages, and transplants.

***

# Research
### Benchmarking System
We want to check the latencies and throughput of operations to get estimated performance:
- How much does a transplant cost?
- What is the average cost to access DRAM?
- What is the throughput in best case scenario ? (e.g. Matrix multiply)



***
# System development

Here's a resume of what's working (with QEMU attached):
- Classic page faults: FPGA demanding pages to read and write (any test)
- Cache evictions and write back due to page synchronisation (any test)
- TLB eviction due to page synchronisation (any test)
- Page synchronisation: QEMU requesting an FPGA page to modify (multiple tests)
- Page permission changes on segfault -> recall page from FPGA and update permissions (`test_memsvc_segfault.c`)
- Page evictions when forking -> clearing TLB's, synchronising modified pages (`fork.c`)
- Forking a simple program (`fork.c`)

Here's the major bug fixes we are working on:
- Be able to load a binary with DevteroFlex attached -> `loader.c`
- Be able to run in the FPGA correctly -> fix MMU-QEMU interface / AXI-AXIL assumption dependencies

What's next:
- Pinpoint why `puts.c` is not working
- Be able to run multiple cpu's with QEMU

***
## System calls

Methodology:
1. Create a small unit test with system call
2. If the unit test fails, run in debug mode to find the point of divergence
3. Fix one by one till the full system call passes


#### List of all syscalls
| SYSCALLS | | | | | |
| -------- |-|-|-|-|-|
| FILE | openat :heavy_check_mark: | access | read :heavy_check_mark: | write :x: (`puts.c`) | close :heavy_check_mark: |
|      | pread64  | newfstatat
| MEM  | mmap :heavy_check_mark: | mremap :heavy_check_mark: | mprotect :heavy_check_mark: | munmap :heavy_check_mark: | brk :heavy_check_mark: | 
| THREAD | set_tid_address | arch_prctl | set_robust_list (LOCK) | exit_group
| SCHEDULE | rseq | | RESOURCES | prlimit64
| FUNCTION | getrandom 


#### More detailed list
System call | Status | Which test? | Why is it not working? | Expected fix
-|-|-|-|-
||
| Threads |
fork              | :heavy_check_mark: | fork.c, loader.c | | Make sure add a copy on write to strengthen it
exec              | Works? | loader.c | At 80% of the loader execution we received an IRQ that made verification crash | Fix QEMU singlestepping with IRQ [#35](https://github.com/parsa-epfl/KnockoutKraken/issues/35)
exit_group        | ? | loader.c | loader.c crashed before trying to execute this syscall
set_tid_address, arch_prctl, set_robust_list, | ? | No test file yet, confirmed whenever they are included in `loader.c`
||
| File |
openat          | :heavy_check_mark: | test_fopen.c
read            | :heavy_check_mark: | test_fread.c, test_fread_buffer.c
write           | :x: | puts.c | Sometimes it runs till the end of the syscall, but printed data is trashed | Pinpoint fix by rerunning in debug mode
close           | :heavy_check_mark: | test_fclose.c |
access, newfstatat, pread64 | ? | no test yet
| Memory |
mmap            | :heavy_check_mark: | test_mmap_strong.c, test_memsvc_segfault.c | | 
mremap          | :heavy_check_mark: | test_mmap.c, test_memsvc_segfault.c        | | 
mprotect        | :heavy_check_mark: | test_mmap.c, test_memsvc_segfault.c        | | 
munmap          | :heavy_check_mark: | test_mmap_strong.c, test_memsvc_segfault.c | | 
brk             | :heavy_check_mark: | puts.c, fopen.c
||
| Extra |
clock_nanosleep() | :heavy_check_mark: | sleep.c | [#35](https://github.com/parsa-epfl/KnockoutKraken/issues/35) | 
getpid()          | :heavy_check_mark: | getpid.c
rt_sigaction()    | | test_memsvc_segfault.c | Registers segfault routine 
access, rseq, prlimit64, getrandom | ? | No test yet

***
## Known errors due to QEMU:
- Running multiple CPU's: managing when the CPU sleeps (EXCP_HALTED) flag on transplants [#36](https://github.com/parsa-epfl/KnockoutKraken/issues/36)
- IRQ's (due to icount depleted) singlestepping error in debug mode [#36](https://github.com/parsa-epfl/KnockoutKraken/issues/36) [#35](https://github.com/parsa-epfl/KnockoutKraken/issues/35)

***

## Known errors due to AWS FPGA
1. We see divergence between simulation and FPGA where it deadlocks on the FPGA
2. Only difference is AXI interconnect, as rest is a blackbox
3. We brought up the AWS simulation infrastructure to pinpoint the error (1rst April - 17th April)
4. The AWS simulation showed us that operation ordering can come up in different order

Bug: Translation to the MMU and informing the MMU that the transaction is available can be executed in the wrong order
Fix: Disassociate AXIL-AXI order assumption by using AXI protocol and introducing polling registers
1. Fix transplants unit - (20th April - 25th April) [#51](https://github.com/parsa-epfl/KnockoutKraken/pull/51)
2. Fix MMU - (28th April - 12th May) [branch](https://github.com/parsa-epfl/KnockoutKraken/tree/rm-mmu-queue-axil)

***

## Architectural errors (RTL)
### MMU
- Page Table set fetched from DRAM that leads to set duplication [#52](https://github.com/parsa-epfl/KnockoutKraken/issues/52)

### Pipeline
- Add again support for MADD/MSUB instruction (3-sources data-processing 3DP)


***

Forecast of how long it's going to take to finish the errors to execute SPEC:
