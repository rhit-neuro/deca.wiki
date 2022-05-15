# Linux
## Development environment
Outside of any Docker container, open a terminal and `cd` into your `deca` repo. We will create a Docker container named `fsenv` to build Linux.
```bash
docker pull rhitdeca/firesim-software-env
docker run -it -v $(pwd):/project --name fsenv rhitdeca/firesim-software-env:latest bash
```

## Performance counters
For a detailed explanation of performance counters, see [Performance Counters](statistics). Performance counters are special registers for counting specific processor events (e.g. floating point operations, cache misses, etc.). These counters can be recorded while a program runs to measure its performance. We have a program for reading and recording these counters, [statistics-gathering](https://github.com/rhit-neuro/statistics-gathering). You should go ahead and compile this program now. Open a new terminal and run the following:
```bash
git clone https://github.com/rhit-neuro/statistics-gathering.git
cd statistics-gathering
docker run -it --rm -v $(pwd):/project rhitdeca/firesim-software-env
make
exit
```
This will produce a RISC-V executable named `hpm_counters`.

RISC-V lets you specify which events should be counted by performance counters. This configuration must be done in the bootloader which requires us to modify the bootloader and recompile it with Linux.

We created a patch that sets up the performance counters to count events that we deemed important. You can see which counters count what [here](https://github.com/rhit-neuro/statistics-gathering/blob/master/default_hpm_values.txt). Run the following in your `fsenv` Docker container to setup your performance counters:
```bash
cd firesim-software
git submodule update --init
cd riscv-pk
git apply ../../patches/riscv-pk/bbl-perf-counters.patch
cd ..
```

## Attempt to Build Linux
Now you're ready to perform the first attempt to build RISC-V Linux. Don't be scared when you get an error, this is expected. This will create a few files that we need to edit before we can successfully build Linux. Make sure you're in the `fsenv` Docker container in the `/project/firesim-software` directory before running the following:
```bash
./sw-manager.py -c br-disk.json build
```


## Fix Dependencies
In Ubuntu file explorer navigate to your local clone of rhit-neuro/deca. Locate the file "create_inode.c" likely located at deca/firesim-software/br/buildroot/output/build/host-e2fsprogs-1.43.4/misc/create_inode.c

Open this file and change all function calls from "copy_file_range" to "copy_file_chunk". This will fix the error thrown in the last step. 

## Build Linux
Now you're ready to actually build RISC-V Linux. Again make sure you're in the `fsenv` Docker container in the `/project/firesim-software` directory before running the following:
```bash
./sw-manager.py -c br-disk.json build
```

This will compile Linux with your modified bootloader. This will create two files in the `images` directory.
- `br-disk-bin` - This binary is the bootloader bundled with your RISC-V Linux kernel as its payload
- `br-disk.img` - This is your ext2 root filesystem for Linux