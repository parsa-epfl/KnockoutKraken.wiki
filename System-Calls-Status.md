System call|Status|Which test?|Why is it not working?|Expected fix
-|-|-|-|-
| To run with DevteroFlex attached |
||
fork              | Doesn't work | loader.c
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
mmap            | Works | test_mmap_strong.c, test_memsvc_segfault.c
mremap          | Works | test_mmap.c, test_memsvc_segfault.c
mprotect        | Works | test_mmap.c, test_memsvc_segfault.c
munmap          | Works | test_mmap_strong.c, test_memsvc_segfault.c
brk             | Works | puts.c, fopen.c
set_tid_address | |
arch_prctl      | |
set_robust_list | |
exit_group      | |
rseq            | |
prlimit64       | |
getrandom       | Doesn't Work | puts.c
rt_sigaction()  | | test_memsvc_segfault.c
| Extra |
||
clock_nanosleep() | Doesn't work | sleep.c
getpid()          | Works | getpid

