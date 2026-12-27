# libnoexec

libnoexec: disable [exec(3)](https://man.iscode.ca/exec.3) for dynamically linked executables

# DESCRIPTION

libnoexec prevents dynamically linked executables from calling [exec(3)](https://man.iscode.ca/exec.3) and optionally [fork(2)](https://man.iscode.ca/fork.2).

# EXAMPLES

```bash
$ LD_PRELOAD=libnoexec.so sh -c "ls"
sh: 1: ls: Permission denied

# echo is a shell builtin
$ LD_PRELOAD=libnoexec.so sh -c "echo test"
test

$ LD_PRELOAD=libnoexec.so LIBNOEXEC_FORK=1 sh -c "echo $$; ( echo $$ ) &  echo $$"
25341
sh: 0: Cannot fork
```

# ENVIRONMENT VARIABLES

LIBNOEXEC_FORK
: set to any value to disallow executables from calling [fork(2)](https://man.iscode.ca/fork.2) (or
 [clone(2)](https://man.iscode.ca/clone.2)) on linux) (default: unset)
