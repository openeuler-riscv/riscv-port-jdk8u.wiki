### 编译环境搭建
#### 交叉编译环境
- 当没有实体开发板或开发板性能较弱的时候，可以使用x86的主机交叉编译的方法进行构建。
- 构建工具链和编译所需额外库可以参考：https://github.com/openeuler-mirror/bishengjdk-11/blob/risc-v/BUILDING.md
- 也可以使用这里的docker环境：https://cr.openjdk.org/~fyang/openjdk-riscv-port/BuildRISCVJDK.md

#### native编译环境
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