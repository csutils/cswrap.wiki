# csexec

## Quick Demo (x86_64 only for now)
Install `csexec`, which is available in the `cswrap` package:
```sh
$ sudo yum install csexec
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

We can also use `csexec` to dynamically analyze unmodified source RPM packages:
```sh
$ sudo yum install cswrap koji rpm-build valgrind
$ koji download-build -a src logrotate-3.17.0-3.fc33
$ sudo yum builddep ./logrotate-3.17.0-3.fc33
$ export PATH=$(cswrap --print-path-to-wrap):$PATH
$ export CSWRAP_ADD_CFLAGS=-Wl,--dynamic-linker,/usr/bin/csexec-loader
$ export CSEXEC_WRAP_CMD=$'valgrind\a--quiet\a--xml=yes\a--xml-file=/tmp/logrotate-valgrind-%p-%n.xml'
$ rpmbuild --rebuild ./logrotate-3.17.0-3.fc33.src.rpm
```

The above can be achieved in a more user-friendly way with an [experimental version of csmock](https://github.com/kdudka/csmock/pull/27):
```sh
$ sudo yum install koji csmock-plugin-valgrind
$ koji download-build -a src logrotate-3.17.0-3.fc33
$ csmock -t valgrind -r fedora-rawhide-x86_64 ./logrotate-3.17.0-3.fc33.src.rpm
$ tar -xvf ./logrotate-3.17.0-3.fc33.tar.xz '*/valgrind-capture/'
```