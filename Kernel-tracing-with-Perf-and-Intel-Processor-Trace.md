# Getting set up

### Check if Intel PT is supported

Check if PT is supported in your system with the below command.
```
ls /sys/devices/intel_pt/format
```

### Installing Perf


Perf is by default available in the latest Linux Kernels. In case Perf is not available, follow the below steps to install perf.

The example below is for a Debian-based system, specifically Ubuntu 20.04 in this case, although there is a package list also for Fedora. We will need 4G of disk space.

git is needed:
```
sudo apt-get install git
```
perf is in the Linux source tree so get that:
```
$ cd
$ mkdir git
$ cd git
$ git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

Get the minimum tools to build it:
```
sudo apt-get install build-essential flex bison
```
It should be possible to build perf at this stage but it will be missing essential features. Add some more development libraries:
```
sudo apt-get install libelf-dev libnewt-dev libdw-dev libaudit-dev libiberty-dev libunwind-dev libcap-dev libzstd-dev libnuma-dev libssl-dev python3-dev python3-setuptools binutils-dev gcc-multilib liblzma-dev
```
Note, with v5.19 and earlier, python3-distutils was used instead of python3-setuptools, but that was changed in [this commit](http://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ee87a0841aa538ab7ad49cf5679ac5ea2682c909).

Aside: example packages for Fedora instead of Ubuntu:
```
sudo yum install flex bison gcc make elfutils-libelf-devel elfutils-devel libunwind-devel python-devel libcap-devel slang-devel binutils-devel numactl-devel openssl-devel
```
To build perf (with script bindings for python3 instead of python2) and put it in ~/bin/perf :
```
$ cd ~/git/linux
$ PYTHON=python3 make -C tools/perf install
```
To use ~/bin/perf, ~/bin must be in $PATH. In Ubuntu, that is added automatically when a user logs in if the ~/bin directory exists (refer ~/.bashrc). If it is not in $PATH, log out and in again. We can echo $PATH to check:
```
$ echo $PATH /home/user/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
$ which perf /home/user/bin/perf
```

### Install XED to decode the trace dump
```
$ cd ~/git
$ git clone https://github.com/intelxed/mbuild.git mbuild
$ git clone https://github.com/intelxed/xed
$ cd xed
$ ./mfile.py --share
$ ./mfile.py examples
$ sudo ./mfile.py --prefix=/usr/local install
$ sudo ldconfig
$ find . -type f -name xed
./obj/wkit/examples/obj/xed
$ cp ./obj/wkit/examples/obj/xed /usr/local/bin
```

### Some sample PT tracing commands 

Trace program:
```
perf record -e intel_pt// program
```
Trace the whole system for 1 second
```
perf record -e intel_pt// -a sleep 1
```
Trace CPU 0 for 1 second
```
perf record -C 0 -e intel_pt// -a sleep 1
```
Trace already running the program.
```
perf record --pid $(pidof program) -e intel_pt//
```

### Commands to record kernel trace

Get the PID of the kernel thread which has to be traced(Eg:ksoftirqd/0)
'''
ps -aux
'''

Command to record the trace and decode the trace
```
sudo perf record -a --kcore -e intel_pt//k --pid <PID>

sudo perf script --insn-trace --xed -C0 -F-dso,-comm,-tid,+flags,+ipc
```

Sample trace output for ksoftirqd/0:

![image](https://user-images.githubusercontent.com/65296554/195739194-ace37ee0-df74-494f-b2f3-e1f11def9649.png)

We are planning to use the above commands to collect trace for the specific threads we want to debug. 



## Reference
https://halobates.de/blog/p/410 

https://perf.wiki.kernel.org/index.php/Perf_tools_support_for_Intel%C2%AE_Processor_Trace
