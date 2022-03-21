System call|Status|Which test?
-|-|-
openat | test_fopen.c
access |
read | Verified | test_fread.c
write | Verifying | puts.c
close | Verified, with an exception | test_fclose.c
pread64|
newfstatat| Verified by accident. Called initially by glib. | puts.c
mmap| test_mmap.c
mremap| test_mmap.c
mprotect| test_mmap.c
munmap| test_mmap.c
brk| Verified by accident. Called initially by glib. | puts.c
set_tid_address|
arch_prctl|
set_robust_list|
exit_group|
rseq|
prlimit64|
getrandom| Verified by accident. Called initially by glib. | puts.c
