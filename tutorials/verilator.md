# Verilator
The verilator is a cycle-accurate verilog simulator that is include in the [rocket-chip](https://github.com/freechipsproject/rocket-chip/tree/7cd3352c3b802c3c50cb864aee828c6106414bb3) directory that is used in the [fpga-zynq](https://github.com/ucb-bar/fpga-zynq) repository inside our [deca](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca) repository. These verilator simulations are compiled and ran inside the emulator folder. The verilator can be used to test the custom accelerator that is created by showing a cycle by cycle output of what happens when running specific tests written in either c or assembly.

## Development Environment
We used docker to simplify setting up development environments. Make sure you are using your container for the docker image, [deca-docker/rocket-chip-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/rocket-chip-env#running-for-the-first-time). Look inside this repository for instructions on how to run your docker container for the deca repository.

## Writing Assembly Tests
The first step to using the verilator is to write custom assembly tests. This is done inside the verilator-tests folder in the deca repository.

```bash
cd /project/verilator-tests
```
Make a directory that will contain the assembly tests you will create.

```bash
mkdir myAccelerator
cd myAccelerator
```

Create an assembly file

Create a Makefrag file.

```bash
touch Makefrag
```

Inside the Makefrag, put:

```Makefile
#=======================================================================
# Makefrag for mult tests
#-----------------------------------------------------------------------

mult_sc_tests = \
	doMult \

mult_p_tests = $(addprefix mult-p-, $(mult_sc_tests))
mult_v_tests = $(addprefix mult-v-, $(mult_sc_tests))

spike_tests += $(mult_p_tests) $(mult_v_tests)
```

## Compiling and Building Assembly Tests

## Run Verilator

## Helpful Resources

The [riscv-tests](https://github.com/riscv/riscv-tests/tree/ba39c5fc2885eb1400d6f9e13ae6c7588c1c1241) repository explains more on how writing the assembly tests work. 