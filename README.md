# Install dependencies:
```
sudo apt update
sudo apt install -y \
  git cmake ninja-build \
  gcc-arm-none-eabi \
  libnewlib-arm-none-eabi \
  libstdc++-arm-none-eabi-newlib \
  python3
```

# Clone the SDK ONCE in the machine
```
cd ~
git clone https://github.com/raspberrypi/pico-sdk.git
cd pico-sdk
git submodule update --init
```

then add to path:
```
export PICO_SDK_PATH=$HOME/pico-sdk
```

# First build:
```
mkdir build && cd build
cmake .. -G Ninja -DPICO_BOARD=pico_w
ninja
```

