System call|Status|Which test?
-|-|-
openat |
access |
read | Verified | test_fread.c
write | Verifying | puts.c
close | Verified, with an exception | test_fclose.c
pread64|
newfstatat| Verified by accident. Called initially by glib. | puts.c
mmap|
mremap|
mprotect|
munmap|
brk| Verified by accident. Called initially by glib. | puts.c
set_tid_address|
arch_prctl|
set_robust_list|
exit_group|
rseq|
prlimit64|
getrandom| Verified by accident. Called initially by glib. | puts.c
