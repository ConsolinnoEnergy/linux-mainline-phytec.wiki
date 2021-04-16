Welcome to the linux-mainline-phytec wiki!

# Prepare crosscompile
* Download https://releases.linaro.org/components/toolchain/binaries/latest-7/arm-linux-gnueabihf/
* Extract into /opt/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf

# Load Default config
```

```

# Compile Kernel

```
CORES=6
ARCH=arm CROSS_COMPILE=/opt/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- make zImage -j$CORES
ARCH=arm CROSS_COMPILE=/opt/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- make dtbs -j$CORES
```