# manual-test



## Getting started

Push a branch with the following files:
- Image.gz
- dtbs.tar.xz
- modules.tar.xz

Those can be obtained with:

export PATH=$HOME/tools/arm-gnu-toolchain-13.2.Rel1-x86_64-aarch64-none-linux-gnu/bin:$PATH
make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- O=build defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- O=build dtbs Image.gz modules
make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- O=build dtbs Image.gz modules_install INSTALL_MOD_PATH=./modules_dir 

cp build/arch/arm64/boot/Image.gz /path/to/repo/
(cd arch/arm64/boot/)
(cd modules_dir; find . | cpio -R +0:+0 -o -H newc | gzip --best > /path/to/repo/modules.cpio.gz)