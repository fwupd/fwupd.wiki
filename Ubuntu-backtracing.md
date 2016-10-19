## Backtrace
By default Ubuntu buildd's strip debug symbols and places them in
ddebs.   To get a stack trace from attaching a local debugger you will need them
locally installed.

You can find the debug symbols that match your architecture and version
here. Install all 3 packages that match your architecture and version
(libdfu1, libfwupd1, fwupd).
http://ddebs.ubuntu.com/ubuntu/pool/main/f/fwupd/

In Ubuntu 16.10 the current version is _0.7.2-0ubuntu1_.  So if you have the most common _amd64_ architecture installed these are the packages you need:

http://ddebs.ubuntu.com/ubuntu/pool/main/f/fwupd/fwupd-dbgsym_0.7.2-0ubuntu1_amd64.ddeb

http://ddebs.ubuntu.com/ubuntu/pool/main/f/fwupd/libdfu1-dbgsym_0.7.2-0ubuntu1_amd64.ddeb

http://ddebs.ubuntu.com/ubuntu/pool/main/f/fwupd/libfwupd1-dbgsym_0.7.2-0ubuntu1_amd64.ddeb

After installing those packages follow the directions at https://wiki.ubuntu.com/Backtrace#Already_running_programs to attach gdb to the fwupd process.