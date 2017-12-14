https://github.com/zcash/zcash/wiki/1.0-User-Guide

安装成功之后，运行命令，如果提示：
./zcashd: error while loading shared libraries: libgomp.so.1: cannot open shared object file: No such file or directory

执行下面的步骤：
Check GCC version
gcc/g++ 4.9 or later is required. Zcash has been successfully built using gcc/g++ versions 4.9 to 7.x inclusive. Use g++ --version to check which version you have.
On Ubuntu Trusty, if your version is too old then you can install gcc/g++ 4.9 as follows:
$ sudo add-apt-repository ppa:ubuntu-toolchain-r/test
$ sudo apt-get update
$ sudo apt-get install g++-4.9


安装时间比较长，安装之后命令行在src下