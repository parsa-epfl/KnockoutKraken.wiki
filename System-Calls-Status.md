System call|Status
-|-
openat |
access |
read | Verified
write | Verifying
close | Verified, with an exception
pread64|
newfstatat| Verified by accident. Called initially by glib.
mmap|
mremap|
mprotect|
munmap|
brk| Verified by accident. Called initially by glib.
set_tid_address|
arch_prctl|
set_robust_list|
exit_group|
rseq|
prlimit64|
getrandom| Verified by accident. Called initially by glib.
