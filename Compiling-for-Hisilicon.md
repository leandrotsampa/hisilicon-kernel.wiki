## Set Environment
```shell
# Set Kernel Arch
export ARCH=arm

# Set Compiler
export CROSS_COMPILE=arm-linux-gnueabi-

# Enable Hisilicon
export CONFIG_MSP=y
```

## Set Config
#### For Hi3798Cv200 SoC
```shell
make hi3798cv200_linux_defconfig
```
#### For Hi3798Mv200 SoC
```shell
make hi3798mv200_linux_defconfig
```

## Compile
```shell
make uImage
```