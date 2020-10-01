# csexec

## Quick Demo
Install an experimental build of cswrap from copr:
```sh
$ sudo yum copr enable kdudka/csexec
$ sudo yum install cswrap
$ sudo yum update glibc
```

Tweak environment such that any build will use `/usr/bin/csexec-loader` as ELF interpreter:
```sh
$ export PATH=$(cswrap --print-path-to-wrap):$PATH
$ export CSWRAP_ADD_CFLAGS=-Wl,--dynamic-linker,/usr/bin/csexec-loader
```

Build a Fedora package as usually:
```sh
$ fedpkg clone -a logrotate
$ cd logrotate
$ fedpkg compile
```

Run the upstream test-suite natively:
```sh
$ cd logrotate-3.17.0/build
$ make check -j16
```

Run the upstream test-suite through `valgrind` (without touching the already built binaries):
```sh
$ sudo yum install valgrind
$ CSEXEC_WRAP_CMD=$'valgrind\a--quiet\a--log-file=/dev/tty\a--leak-check=full' make check
```

Run the upstream test-suite through `strace` (without touching the already built binaries):
```sh
$ sudo yum install strace
$ CSEXEC_WRAP_CMD=$'strace\a-e\aopenat\a-o\a/dev/tty' make check
```