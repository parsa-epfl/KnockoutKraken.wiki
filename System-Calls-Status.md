System call|Status|Which test?
-|-|-
openat | ? | test_fopen.c
access |
read | Verified | test_fread.c
write | Verifying | puts.c
close | Verified, with an exception | test_fclose.c
pread64|
newfstatat| Verified by accident. Called initially by glib. | puts.c
mmap| verifying |test_mmap.c
mremap| verifying |test_mmap.c
mprotect| verifying |test_mmap.c
munmap| verifying |test_mmap.c
brk| Verified by accident. Called initially by glib. | puts.c
set_tid_address|
arch_prctl|
set_robust_list|
exit_group|
rseq|
prlimit64|
getrandom| Verified by accident. Called initially by glib. | puts.c
