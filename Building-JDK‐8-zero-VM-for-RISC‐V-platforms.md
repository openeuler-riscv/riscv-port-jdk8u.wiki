> 注意需要先按照 [Preparation](https://github.com/openeuler-riscv/riscv-port-jdk8u/wiki/Preparation) 构建好编译环境
### 1.zero VM构建
#### 1.1 获取bootjdk(交叉编译)
```
$ wget https://mirrors.tuna.tsinghua.edu.cn/Adoptium/8/jdk/x64/linux/OpenJDK8U-jdk_x64_linux_hotspot_8u442b06.tar.gz
$ tar -xzvf OpenJDK8U-jdk_x64_linux_hotspot_8u442b06.tar.gz
```
#### 1.2 获取jdk源码
```
$ git clone -b master https://github.com/openeuler-riscv/riscv-port-jdk8u.git
```
#### 1.3 添加risc-v的zero支持
```
$ cd riscv-port-jdk8u
$ wget https://gitee.com/src-openeuler/openjdk-1.8.0/raw/bfc1063e9760d5dc8b26e97a2a896a1f98770924/add-riscv64-support.patch
$ git apply add-riscv64-support.patch
$ bash common/autoconf/autogen.sh
```
#### 1.4 编译命令(两种情况，选择对应的方式即可)
##### 1.4.1 交叉编译configure
```
CC=<path-to-toolchain>/riscv64-unknown-linux-gnu-gcc \
CXX=<path-to-toolchain>/riscv64-unknown-linux-gnu-g++ \
bash configure \
--with-sysroot=<path-to-toolchain>/sysroot \
--openjdk-target=riscv64-unknown-linux-gnu \
--with-boot-jdk=<path-to-bootjdk>/jdk8u442-b06 \
--with-jvm-variants=zero \
--with-debug-level=release \
--with-native-debug-symbols=none \
--x-includes=<path-to-toolchain>/sysroot/usr/include/X11/extension \
--x-libraries=<path-to-toolchain>/sysroot/usr/lib \
--with-cups=<path-to-toolchain>/sysroot/usr/include/cups \
--with-freetype-include=<path-to-toolchain>/sysroot/usr/include/freetype2 \
--with-freetype-lib=<path-to-toolchain>/sysroot/usr/lib \
--with-extra-cflags="-Wno-error" 
```
将命令中的`<path-to-xx>`替换成实际路径即可。
##### 1.4.2 native编译configure
```
bash configure \
--with-jvm-variants=zero \
--with-debug-level=release \
--with-native-debug-symbols=none \
--with-extra-cflags="-Wno-error" 
```
##### 1.5 make构建
```
$ make JOBS=$(nproc/2) CONF=linux-riscv64-normal-zero-release all
```
生成的镜像位于`build/linux-riscv64-normal-zero-release/images/j2sdk-image`