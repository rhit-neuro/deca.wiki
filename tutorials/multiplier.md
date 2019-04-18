# Multiplier Accelerator Tutorial
This tutorial will walk you through the steps to create a simple RoCC accelerator that will multiply two integers. The tutorial covers how to create the hardware accelerator, how to write software that utilizes it, and how to run it on RISC-V Linux on a Zedboard.

  - [Hardware](#hardware)
    - [Development environment](#development-environment)
    - [Design accelerator](#design-accelerator)
    - [Test accelerator](#test-accelerator)
    - [Integrate accelerator with rocket chip](#integrate-accelerator-with-rocket-chip)
    - [Verilator tests](#verilator-tests)
    - [Build Rocket Chip](#build-rocket-chip)
  - [Software](#software)
    - [Development environment](#development-environment-1)
    - [RoCC macro](#rocc-macro)
    - [C/C++ code](#cc-code)
    - [Compile](#compile)
  - [Linux](#linux)
    - [Development environment](#development-environment-2)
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

After installing Docker, follow the instructions in [deca-docker/rocket-chip-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/rocket-chip-env#running-for-the-first-time) to setup your Docker container for hardware development. These instructions will startup a Docker container with the name `rcenv`. **You'll want to be sure you're using this container for the rest of the hardware subsections**

Inside your Docker container, run:
```bash
git submodule update --init --recursive
```
This will download all submodules required for development. **You need to do this inside the docker container**.

### Design accelerator
Now, you want to go to the /project/rocc/accelerators directory so you  can create your accelerator.

```bash
cd /project/rocc/accelerators
```

For each new accelerator, we create a new folder for it.
```bash
mkdir myMultState
cd myMultState
```
Create a file called `MyMultState.scala`.

```bash
touch MyMultState.scala
```

Put the following into `MyMultState.scala`.

```scala
// Used to test the functionality of the RoCC Interface
package myMultState

import chisel3._
import chisel3.util._

// A simple module that takes in two numbers and multiples them together
class MyMultState extends Module{
       val io = IO(new Bundle {
               val req = Flipped(Decoupled(new Bundle {
                       val one = Input(UInt(64.W))
                       val two = Input(UInt(64.W))
               }))
               val resp = Decoupled(new Bundle {
                       val out = Output(UInt(64.W))
               })
       })

       val s_idle :: s_mult :: s_m_wait :: s_wait :: s_resp :: Nil = Enum(5)
       val state = RegInit(s_idle)

       val first = RegInit(10.U(64.W))
       val second = RegInit(11.U(64.W))
       val output = RegInit(12.U(64.W))

       io.req.ready := (state === s_idle)
       io.resp.valid := (state === s_resp)
       io.resp.bits.out := output

       when(io.req.fire()){
           state := s_mult
           first := io.req.bits.one
           second := io.req.bits.two
       }

       printf("first: %d second: %d output: %d\n",first,second,output);

       when(state === s_mult){
           state := s_m_wait
           output := first * second
       }

       when(state === s_m_wait){
           state := s_wait
       }

       when(state === s_wait){
           state := s_resp
       }

       when(io.resp.fire()){
           state := s_idle
       }

       printf("req: ready %d   valid %d -- resp:  ready %d  valid %d -- %d * %d = %d\n",
     io.req.ready, io.req.valid, io.resp.ready, io.resp.valid, io.req.bits.one, io.req.bits.two, io.resp.bits.out)
}
```

### Test accelerator
Now we want to go to `/project/rocc/sbt/tests` in order to create the tests for `MyMultState.scala` then create a folder called `myMultState` and create the files `MyMultStateTest.scala` and `Launcher.scala.

```bash
cd /project/rocc/sbt/tests
mkdir myMultState
cd myMultState
touch MyMultStateTest.scala
touch Launcher.scala
```

Put the following inside `MyMultStateTest.scala`:

```scala
package multState

import chisel3.iotesters.{ChiselFlatSpec, Driver, PeekPokeTester}
import chisel3.iotesters.PeekPokeTester
import chisel3._

class MultStateTest(c: MultState) extends PeekPokeTester(c) {

     // s_idle
     poke(c.io.req.bits.one,5.U)
     poke(c.io.req.bits.two,10.U)
     poke(c.io.req.valid,true.B)
     expect(c.io.req.ready,true.B)
     expect(c.io.resp.valid,false.B)
     step(1)
     // s_mult
     poke(c.io.resp.ready,true.B)
     expect(c.io.req.ready,false.B)
     expect(c.io.resp.valid,false.B)
     step(1)
     //s_m_wait
     expect(c.io.req.ready,false.B)
     expect(c.io.resp.valid,false.B)
     step(1)
     //s_wait
     expect(c.io.req.ready,false.B)
     expect(c.io.resp.valid,false.B)
     step(1)
     expect(c.io.req.ready,false.B)
     expect(c.io.resp.valid,true.B)
     expect(c.io.resp.bits.out,50.U)
     //s_resp
     step(1)
     //s_idle
     expect(c.io.req.ready,true.B)
     expect(c.io.resp.valid,false.B)
}
```

Put the following inside `Launcher.scala`:

```scala
package myMultState

import chisel3._
import chisel3.iotesters.{Driver, TesterOptionsManager}
import utils.TesterRunner

object Launcher {
  val tests = Map(
    "MyMultState" -> { (manager: TesterOptionsManager) =>
       Driver.execute(() => new MyMultState(), manager) {
         (c) => new MyMultStateTests(c)
       }
    }
  )

  def main(args: Array[String]): Unit = {
    TesterRunner("myMultState", tests, args)
  }
}
```

Now, start up the sbt command line.

```bash
sbt
```

Then, in the sbt command line, launch the test for `MyMultState.scala`.

```bash
sbt:chisel-lut> test:runMain myMultState.Launcher MyMultState
```

### Integrate accelerator with rocket chip
Now, we need to [integrate the accelerator with the rocket chip](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca/tree/master/rocc/accelerators). First, you need to go to the /project/rocc/accelerators/myMultState directory and create our interface scala file that helps connect our accelerator to the Rocket Chip.

```bash
cd /project/rocc/accelerators/myMultState
touch MyMultStateAccelerator.scala
```

Put the following code inside `MyMultStateAccelerator.scala`:

```scala
package myMultState

import Chisel._
import freechips.rocketchip.tile._
import freechips.rocketchip.config._

class  MyMultStateAccelerator(implicit p: Parameters) extends LazyRoCC {
 override lazy val module = new MultStateAcceleratorModule(this)
}

class MyMultStateAcceleratorModule(outer: MultStateAccelerator, n: Int = 4)(implicit p: Parameters) extends LazyRoCCModule(outer)
 with HasCoreParameters {

 val funct = io.cmd.bits.inst.funct
 val doMult = funct === UInt(0)

 //val output = RegInit(6.U(64.W))//Wire(UInt(6,64))

 val one = RegInit(7.U(64.W))
 val two = RegInit(8.U(64.W))
 val result = RegInit(9.U(64.W))

 val multState = Module(new MyMultState())

 val s_idle :: s_req_mult :: s_resp_mult :: s_wait :: s_resp :: Nil = Enum(5)
 val state = RegInit(s_idle)
 // datapath

 multState.io.req.valid := (state === s_req_mult)
 multState.io.resp.ready := (state === s_resp_mult)

 val req_rd = Reg(io.resp.bits.rd)

 when (io.cmd.fire()) {
     //req_rd := io.cmd.bits.inst.rd
     state := s_req_mult
     one := io.cmd.bits.rs1
     two := io.cmd.bits.rs2
     mult.io.req.bits.one := io.cmd.bits.rs1
     multState.io.req.bits.two := io.cmd.bits.rs2
     req_rd := io.cmd.bits.inst.rd
 }

 printf("one: %d two: %d result: %d\n",one,two,result);

 when(multState.io.req.fire()) {
   state := s_resp_mult
   mult.io.req.bits.one := one
   multState.io.req.bits.two := two
   result := one * two
 }

 when(multState.io.resp.fire()) {
   state := s_wait
 }

 when(state === s_wait) {
   state := s_resp
 }

 when (io.resp.fire()) {
   state := s_idle
 }
 // control

 printf("cmd: ready %d   valid %d -- resp:  ready %d  valid %d -- %d * %d = %d\n",
     io.cmd.ready, io.cmd.valid, io.resp.ready, io.resp.valid, io.cmd.bits.rs1, io.cmd.bits.rs2, io.resp.bits.data)

 io.cmd.ready := (state === s_idle)
   // command resolved if no stalls AND not issuing a load that will need a request

 // PROC RESPONSE INTERFACE
 io.resp.valid := (state === s_resp)
   // valid response if valid command, need a response, and no stalls
 io.resp.bits.rd := req_rd
   // Must respond with the appropriate tag or undefined behavior
 io.resp.bits.data := multState.io.resp.bits.out
   // Semantics is to always send out prior accumulator register value

 io.busy := (state =/= s_idle)
   // Be busy when have pending memory requests or committed possibility of pending requests
 io.interrupt := false.B
   // Set this true to trigger an interrupt on the processor (please refer to supervisor documentation)
 io.mem.req.valid := false.B

}
```

Now we need to add configurations inside `/project/rocc/accelerators/config/AcceleratorConfigs.scala`.

```bash
cd /project/rocc/accelerators/config
```

Put the following inside `AcceleratorConfigs.scala`:

```scala
// The following line goes with the rest of the imports
import myMultState._

// My Multiply State Accelerator
class MyMultStateAcceleratorConfig extends Config(
 new WithMyMultStateAccelerator ++ new DefaultConfig)

class WithMyMultStateAccelerator extends Config((site, here, up) => {
     case RocketTilesKey => up(RocketTilesKey, site).map { r =>
       r.copy(rocc = Seq(
         RoCCParams(
           opcodes = OpcodeSet.custom0,
           generator = (p: Parameters) => {
             val myMultiplierState = LazyModule(new myMultState.MyMultStateAccelerator()(p))
             myMultiplierState})
         ))
     }
})
```

Now, we need to go to `/project/rocc/sbt/` and edit the file `build.sbt`.

```bash
cd /project/rocc/sbt
```
Inside `build.sbt`, look for the following line:

```scala
excludeFilter in unmanagedSources := ...
```
At the end of that line (do not delete anything), add the following:

```scala
|| "MyMultStateAccelerator.scala"
```

### Verilator tests
For detailed explanation on how to write general verilator tests and use the verilator, go [here](tutorials/Verilator).

#### Write assembly tests
First, we will go to the verilator-tests folder and create a folder, where we will create our assembly test.

```bash
cd /project/verilator-tests
mkdir myMultState
cd myMultState
touch myMultStateTest_0.S
touch Makefrag
```

Inside myMultStateTest_0.s, put the following assembly:

```assembly
#include "riscv_test.h"
#include "riscv_test_rocc.h"
#include "xcustom.h"

#define FUNCT_DO_MULT 0

#define CUSTOM_X 0


    RVTEST_WITH_ROCC # Define TVM used by program

start:

    RVTEST_CODE_BEGIN

    li x12, 6
    li x13, 7
    ROCC_INSTRUCTION_RAW_R_R_R(CUSTOM_X,11, 12, 13, FUNCT_DO_MULT)   # call doMult macro that is defined in multiplier.h
    li x5, 42
    bne x11, x5, fail
    RVTEST_PASS # success

fail:
    RVTEST_FAIL # failure

    RVTEST_CODE_END # End of test code

RVTEST_DATA_BEGIN

RVTEST_DATA_END
```

Inside the Makefrag, put the following:
```Makefile
#=======================================================================
# Makefrag for myMultState tests
#-----------------------------------------------------------------------

myMultState_sc_tests = \
	myMultStateTest-0 \

myMultState_p_tests = $(addprefix myMultState-p-, $(myMultState_sc_tests))
myMultState_v_tests = $(addprefix myMultState-v-, $(myMultState_sc_tests))

spike_tests += $(myMultState_p_tests) $(myMultState_v_tests)
```

Now you will need to create a patch for `/project/fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa`. This is the directory where the assembly tests are compiled and built.

Download [assembly-tests-base.patch](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca/snippets/26) and use that as your base patch. Put this in the `/project/verilator-tests` folder and name it, `MyMultState_tests.patch`.

#### Things you need to change
-   `+include $(src_dir)/myAccelerator/Makefrag` - change `myAccelerator` to `myMultState`
-   `+$(eval $(call compile_template,myaccelerator,-march=rv64g -mabi=lp64))` - change `myaccelerator` to `myMultState`
-   `+accelerators = myaccelerator-v-myAcceleratorTest_0 myaccelerator-p-myAcceleratorTest_0` - change `myaccelerator` to `myMultState` and `myAcceleratorTest_0` to `myMultStateTest_0`

#### Compiling and Building Assembly Tests
You should now have all the necessary things to compile and build the assembly tests. The following assumes you are in the `/project/verilator-tests` folder.

First, you need to add symbolic links to the `/project/verilator-tests/myMultState` and `/project/verilator-tests/custom` folders.

```bash
ln -s $(pwd)/myMultState $(pwd)/../fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa/myMultState
ln -s $(pwd)/macros/custom $(pwd)/../fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa/macros/custom
```

Now, you need to apply the patch you created above, clean the directory, compile and build our tests, then undo the patch.

```bash
pushd ../fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa/
git apply ../../../../../verilator-tests/MyMultState_tests.patch
make clean
make all
git apply -R ../../../../../verilator-tests/MyMultState_tests.patch
popd
```

Now, we want to move the verilator tests to a folder in /project/verilator-tests.

```bash
mkdir -p output

mv ../fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa/myMultState-p-myMultStateTest_0 output
mv ../fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa/myMultState-v-myMultStateTest_0 output

Now lets remove all the dump files in the isa directory and unlink the symbolic links we added above.

```bash
rm -f ../fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa/*.dump

rm -f $(pwd)/../fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa/myMultState
rm -f  $(pwd)/../fpga-zynq/rocket-chip/riscv-tools/riscv-tests/isa/macros/custom
```
#### Run Verilator
Now you are ready to run your tests on the verilator.

First, start off by uninstalling and reinstalling the symlinks.

```bash
pushd ../scripts
./uninstall-symlinks.sh
./install-symlinks.sh
popd
```

Now, we need to put the verilator test we just created into the `fpga-zynq/rocket-chip/emulator` folder.

```bash
cp output/myMultState-p-myMultStateTest_0 ../fpga-zynq/rocket-chip/emulator
```

Now, go to the `fpga-zynq/rocket-chip/emulator` folder, make the accelerator in the emulator, and run the test(s).

```bash
pushd ../fpga-zynq/rocket-chip/emulator
make CONFIG=MyMultStateAcceleratorConfig
./emulator-freechips.rocketchip.system-MyMultStateAcceleratorConfig +verbose myMultState-p-myMultStateTest_0 2> OUTPUT.txt
popd
```

Inspect the `OUTPUT.txt` file inside the deca/fpga-zynq/rocket-chip/emulator file to see if your test passed or not. It should have passed.

### Build Rocket Chip

For a general explanation on how to build the rocket chip, go [here](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca#building-a-rocket-chip). For the specific example, enter the following 3 lines on the command line.

```bash
make rocket CONFIG=ZynqFPGAMyMultStateConfig ROCKETCHIP_ADDONS=accelerators
make project CONFIG=ZynqFPGAMyMultStateConfig ROCKETCHIP_ADDONS=accelerators
make CONFIG=ZynqFPGAMyMultStateConfig ROCKETCHIP_ADDONS=accelerators
```
## Software
### Development environment
At this point you should either exit the rcenv Docker container (using the `exit` command or the `ctrl`+`D` keyboard shortcut) or open a new terminal fof software development.

Create a directory somewhere for your code to go in. We recommend putting this directory outside of your `deca` directory to help prevent you from accidentally committing code that doesn't belong in `deca`. For this tutorial, we'll assume you named your code directory `mult-code`.

The [rocket-chip-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/rocket-chip-env) Docker image will work for the simple program we'll write in this tutorial. In general, you'll want to create a new Docker image based on our [riscv-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/riscv-env) image that contains any dependencies that your code has. Our [neuro-simulation-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/neuro-simulation-env) is an example of such an image that extends [riscv-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/riscv-env) and has all the dependencies for our [parallel-neuro-simulation](https://ada.csse.rose-hulman.edu/neuroprocessor-group/parallel-neuro-simulation) code.

Start a new `rocket-chip-env` container with access to your `mult-code` folder:
```bash
cd mult-code
docker run -it -v $(pwd):/project --name mult-sw docker.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/rocket-chip-env
```
This will give you a shell inside your Docker container. Your Docker container has the name `mult-sw`. Make sure to run all compilation commands inside this Docker container.

**Note**: The `mult-code` directory on your host machine will be mapped to the `/project` directory in your `mult-sw` Docker container.

**Note**: You do not have to create/edit files from your Docker container shell. Since your Docker container and host machine share the `mult-code` directory, you can edit files in the `mult-code` directory on your host machine using your favorite editor and then compile them from your Docker container.

### RoCC macro
If you just want to get right to using the RoCC macro in your code, download [`xcustom.h`](https://github.com/IBM/rocc-software/blob/baae5c25acccf3b6c16db9f0041d9c2c980b27f0/src/xcustom.h) into your `mult-code` directory:
```bash
wget https://raw.githubusercontent.com/IBM/rocc-software/baae5c25acccf3b6c16db9f0041d9c2c980b27f0/src/xcustom.h
```
Then create a `multiplier.h` file in your `mult-code` directory with the following contents:
```C
#include "xcustom.h"

#define FUNCT_DO_MULT 0

#define doMult(rocc_rd, rocc_rs1, rocc_rs2) \
    ROCC_INSTRUCTION(0, rocc_rd, rocc_rs1, rocc_rs2, FUNCT_DO_MULT)
```
Remember that you can create this file with your favorite editor outside of your Docker container. See [Custom Instructions](tutorials/custom-instructions#multiplierh) for an explanation of this header file.
### C/C++ code
Create a `multiplier.c` file in your `mult-code` directory with the following contents:
```C
#include <stdio.h>
#include <stdlib.h>
#include "multiplier.h"

int main(int argc, char** argv) {
    int num1, num2, result;
    if (argc != 3) {
      printf("Usage: %s <int> <int>\n", agrv[0]);
      return 0;
    }
    num1 = atoi(argv[1]);
    num2 = atoi(argv[2]);

    doMult(result, num1, num2);

    printf("Result: %d\n",result);
    return 0;
}
```
See [Custom Instructions](tutorials/custom-instructions#multiplierc) for an explanation of this file. Essentially, `multiplier.c` is a normal C program that uses our `doMult` macro to interface with our custom multiplier accelerator.

### Compile
Compilation is straightforward, just make sure you're inside your `mult-sw` Docker container in the `/project` directory. Running the following will compile your code to a `multiplier` executable:
```bash
riscv64-unknown-elf-gcc -static -o multiplier multiplier.c
```
**Note**: the `-static` flag is important and is required for the most part with this system. The Linux image your code will run on most likely won't have the libraries your code needs when you start making more complicated projects. The `-static` flag will package up the libraries you need with your code, making it easier to run your application on our Linux image.

## Linux
### Development environment
Follow the instructions in [deca-docker/firesim-software-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/firesim-software-env#running-for-the-first-time) to setup your development environment. These instructions will create a Docker container named `fsenv`. When the instructions mention `<firesim-software repo location>`, they are referring to the `firesim-software` directory in `deca`.

### Performance counters
For a detailed explanation of performance counters, see [Performance Counters](tutorials/statistics). Performance counters are special registers for counting specific processor events (e.g. floating point operations, cache misses, etc.). These counters can be recorded while a program runs to measure its performance. We have a program for reading and recording these counters, [statistics-gathering](https://ada.csse.rose-hulman.edu/neuroprocessor-group/statistics-gathering). You should go ahead and compile this program now. Open a new terminal and run the following:
```bash
git clone git@ada.csse.rose-hulman.edu:neuroprocessor-group/statistics-gathering.git
cd statistics-gathering
docker run -it --rm -v $(pwd):/project docker.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/firesim-software-env
make
exit
```
This will produce a RISC-V executable named `hpm_counters`.

RISC-V lets you specify which events should be counted by performance counters. This configuration must be done in the bootloader which requires us to modify the bootloader and recompile it with Linux.

We created a patch that sets up the performance counters to count events that we deemed important. You can see which counters count what [here](https://ada.csse.rose-hulman.edu/neuroprocessor-group/statistics-gathering/blob/master/default_hpm_values.txt). Run the following in your `fsenv` Docker container to setup your performance counters:
```bash
git submodule update --init
cd riscv-pk
git apply ../../patches/riscv-pk/bbl-perf-counters.patch
cd ..
```
### Build Linux
Now you're ready to build RISC-V Linux. Make sure you're in the `fsenv` Docker container in the `/project` directory before running the following:
```bash
./sw-manager -c br-disk.json build
```
This will compile Linux with your modified bootloader. This will create two files in the `images` directory.
- `br-disk-bin` - This binary is the bootloader bundled with your RISC-V Linux kernel as its payload
- `br-disk.img` - This is your ext2 root filesystem for Linux

## Putting it all together
The section can be completed on your host machine outside of any Docker containers.
### Add files to Linux rootfs
Now we will add our `multiplier` and `hpm_counters` programs to our Linux root filesystem so we can run them on our RISC-V processor. First copy `br-disk.img` and `br-disk-bin` from `firesim-software/images/` to a location of your choice. Now run the following in the same directory you copied the two Linux files to:
```bash
mkdir tomount
sudo mount br-disk.img tomount
```
These commands mount your `br-disk.img` RISC-V Linux filesystem to the `tomount` directory. Next, you should create a new folder in `tomount` to hold your compiled code.
```bash
sudo mkdir tomount/mult
```
**Note**: You'll need to use `sudo` when editing things inside `tomount`.

Now copy `multiplier` and `hpm_counters` to `tomount/mult/`. Then run:
```bash
sudo umount tomount
```
This unmounts `br-disk.img` from `tomount/`, making `br-disk.img` ready to be copied onto your SD card.

### Copy files to SD card
Insert your SD card into your computer and mount it so you can view the files that are on it. Copy the following files to the SD card:
- `br-disk-bin`
- `br-disk.img`
- `deca/fpga-images-zedboard/devicetree.dtb`
- `deca/fpga-images-zedboard/uImage`
- `deca/fpga-images-zedboard/uramdisk.image.gz`
- `deca/fpga-zynq/zedboard/fpga-images-zedboard/boot.bin`

Safely eject your SD card from your computer.

### Run on ZedBoard
| ![](../images/annotated-ZedBoard.png) |
| :---: |
| ZedBoard with important locations marked |

Insert your SD card into the ZedBoard. Connect the ZedBoard to your computer with an Ethernet cable. Connect the ZedBoard's power supply and turn on the ZedBoard with its power switch.

Now you'll need to configure your computer's network to be able to connect to the ZedBoard. In Ubuntu, open the `Network Connections` manager which should look like the image below:

![](../images/network-connections.png)

Click on `Wired connection 1` and then click `Edit`. On the window that pops up next, click on the `IPv4 Settings` tab. In the `Method:` dropdown, select `Manual` and then click `Add` in the `Addresses` section. Set the IP address to `192.168.1.1` with a netmask of `24`. At this point, your window should look like the image below:

![](../images/editing-wired-connection.png)

Click save, then disconnect and reconnect the Ethernet cable from your computer. Now you should be able to connect to the ZedBoard.

Open a new terminal, and run the following to ssh into the ZedBoard's ARM core:
```bash
ssh root@192.168.1.5
```
The password at this stage is `root`. Now you're logged into Linux on the ZedBoard's ARM core. There are some default files in the home directory that we don't really use. The SD card is mounted at `/mnt/boot/`. If you go to this directory, you'll see all the files you copied over to the SD card.

To startup RISC-V Linux on your Rocket Chip on the ZedBoard's FPGA, run:
```bash
cd /mnt/boot
~/fesvr-zynq +blkdev=br-disk.img br-disk-bin
```
The `fesvr` in `fesvr-zynq` stands for "front end server". `fesvr-zynq` acts as an interface between you and the RISC-V core.

When RISC-V Linux finishes booting, use username `root` and password `firesim`. Interacting with RISC-V Linux is laggy and slow, so be patient when typing and waiting for commands to finish.

**Note**: If you press `ctrl`+`C` in RISC-V Linux, it will stop the `fesvr-zynq` application and will kill RISC-V Linux. This has the potential to corrupt your `br-disk.img` filesystem, so **don't press `ctrl`+`C` inside RISC-V Linux**.

Now navigate to your `/mult` folder in RISC-V Linux. From here, try running your `multiplier` program:
```bash
./multiplier 3 7
./multiplier -5 2
./multiplier 19283 0
```
`multiplier` should print out the result of whatever integer multiplication you give it.

You can also collect some statistics while `multiplier` runs. Copy and paste the following 4 lines into your RISC-V terminal at the same time:
```bash
./hpm_counters &;\
./multiplier -3 7;\
killall hpm_counters;\
while pgrep hpm_counters > /dev/null; do sleep 1; done
```
You should now see a file named `statistics.csv` that contains processor statistics collected while running `multiplier -3 7`.