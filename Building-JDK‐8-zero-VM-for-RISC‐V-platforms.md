### 1.编译环境搭建
#### 1.1 交叉编译环境
当没有实体开发板或开发板性能较弱的时候，可以使用x86的主机交叉编译的方法进行构建。

构建工具链和编译所需额外库可以参考：https://github.com/openeuler-mirror/bishengjdk-11/blob/risc-v/BUILDING.md

#### 1.2 native编译环境
以openEuler-24.03-LTS为例，当使用开发板进行编译的时候，需要安装以下依赖：
```
$ sudo dnf install elfutils-extra autoconf alsa-lib-devel binutils \
cups-devel desktop-file-utils elfutils-devel elfutils-extra fontconfig-devel \
freetype-devel giflib-devel gcc gcc-c++ gdb harfbuzz-devel lcms2-devel \
libjpeg-devel libpng-devel libxslt libX11-devel libXi-devel libXinerama-devel \
libXrandr-devel libXrender-devel libXt-devel libXtst-devel nss-devel pkgconfig \
xorg-x11-proto-devel zip unzip javapackages-filesystem tzdata-java  \
nss-softokn-freebl-devel systemtap-sdt-devel java-1.8.0-openjdk-devel
```

### 2.zero VM构建
#### 2.1 获取bootjdk(交叉编译)
```
$ wget https://mirrors.tuna.tsinghua.edu.cn/Adoptium/8/jdk/x64/linux/OpenJDK8U-jdk_x64_linux_hotspot_8u442b06.tar.gz
$ tar -xzvf OpenJDK8U-jdk_x64_linux_hotspot_8u442b06.tar.gz
```
#### 2.2 获取jdk源码
```
$ git clone -b master https://github.com/openeuler-riscv/riscv-port-jdk8u.git
```
#### 2.3 添加risc-v的zero支持
```
$ cd riscv-port-jdk8u
$ wget https://gitee.com/src-openeuler/openjdk-1.8.0/raw/bfc1063e9760d5dc8b26e97a2a896a1f98770924/add-riscv64-support.patch
$ git apply add-riscv64-support.patch
$ bash common/autoconf/autogen.sh
```
#### 2.4 编译命令(两种情况，选择对应的方式即可)
##### 2.4.1 交叉编译configure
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
##### 2.4.2 native编译configure
```
bash configure \
--with-jvm-variants=zero \
--with-debug-level=release \
--with-native-debug-symbols=none \
--with-extra-cflags="-Wno-error" 
```
##### 2.5 make构建
```
$ make JOBS=$(nproc/2) CONF=linux-riscv64-normal-zero-release all
```
生成的镜像位于`build/linux-riscv64-normal-zero-release/images/j2sdk-image`