System call|Status|Which test?
-|-|-
| For system verification |
||
fork            | Verifying | loader.c
clock_nanosleep()           |           | sleep.c
getpid() | Works | getpid
||
| Used by SPEC |
||
openat          | Works | test_fopen.c
access          | 
read            | Works | test_fread.c, test_fread_buffer.c
write           | Verifying | puts.c
close           | Works | test_fclose.c
pread64         |
newfstatat      | Verified by accident. Called initially by glib. | puts.c
mmap            | Works | test_mmap_strong.c, test_memsvc_segfault.c
mremap          | verifying | test_mmap.c, test_memsvc_segfault.c
mprotect        | verifying | test_mmap.c, test_memsvc_segfault.c
munmap          | Works | test_mmap_strong.c, test_memsvc_segfault.c
brk             | Verified by accident. Called initially by glib. | puts.c, fopen.c
set_tid_address | |
arch_prctl      | |
set_robust_list | |
exit_group      | |
rseq            | |
prlimit64       | |
getrandom       | Verified by accident. Called initially by glib. | puts.c
rt_sigaction()  | | test_memsvc_segfault.c

