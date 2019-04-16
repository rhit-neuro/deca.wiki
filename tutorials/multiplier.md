# Multiplier Accelerator Tutorial
  - [Hardware](#hardware)
    - [Development environment](#development-environment)
    - [Design accelerator](#design-accelerator)
    - [Test accelerator](#test-accelerator)
    - [Integrate accelerator with rocket chip](#integrate-accelerator-with-rocket-chip)
    - [Verilator tests](#verilator-tests)
    - [Build Rocket Chip](#build-rocket-chip)
  - [Software](#software)
    - [RoCC macro](#rocc-macro)
    - [C/C++ code](#cc-code)
    - [Compile](#compile)
  - [Linux](#linux)
    - [Development environment](#development-environment-1)
    - [Performance counters](#performance-counters)
    - [Build Linux](#build-linux)
  - [Putting it all together](#putting-it-all-together)
    - [Add files to Linux rootfs](#add-files-to-linux-rootfs)
    - [Copy files to SD card](#copy-files-to-sd-card)
    - [Run on ZedBoard](#run-on-zedboard)

## Hardware
The only thing you'll want to do before starting the hardware section is clone the [`deca`](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca) repo:
```bash
# Use this if you have SSH keys setup with gitlab
git clone git@ada.csse.rose-hulman.edu:neuroprocessor-group/deca.git
# Otherwise, clone with the https link
git clone https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca.git
```

### Development environment
We use Docker to simplify setting up development environments. Follow the instructions [here](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/blob/master/README.md#setting-up-docker) to setup Docker.

After installing Docker, follow the instructions in [deca-docker/rocket-chip-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/rocket-chip-env#running-for-the-first-time) to setup your Docker container for hardware development. **You'll want to be sure you're using this container for the rest of the hardware subsections**

### Design accelerator
### Test accelerator
### Integrate accelerator with rocket chip
### Verilator tests
### Build Rocket Chip


## Software
### RoCC macro
### C/C++ code
### Compile


## Linux
### Development environment
### Performance counters
### Build Linux


## Putting it all together
### Add files to Linux rootfs
### Copy files to SD card
### Run on ZedBoard