# Put on Zedboard
The section can be completed on your host machine outside of any Docker containers.
This tutorial assumes that you are attempting to put the multiplier accelerator on the zedboard; however, this same process works for all of the accelerators including the LUTROM.

## Add files to Linux rootfs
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

## Copy files to SD card
Insert your SD card into your computer and mount it so you can view the files that are on it. Copy the following files to the SD card:
- `br-disk-bin`
- `br-disk.img`
- `deca/fpga-images-zedboard/devicetree.dtb`
- `deca/fpga-images-zedboard/uImage`
- `deca/fpga-images-zedboard/uramdisk.image.gz`
- `deca/fpga-zynq/zedboard/fpga-images-zedboard/boot.bin`

Safely eject your SD card from your computer.

## Run on ZedBoard
| ![](images/annotated-ZedBoard.png) |
| :---: |
| ZedBoard with important locations marked |

Insert your SD card into the ZedBoard. Connect the ZedBoard to your computer with an Ethernet cable. Connect the ZedBoard's power supply and turn on the ZedBoard with its power switch.

Now you'll need to configure your computer's network to be able to connect to the ZedBoard. In Ubuntu, open the `Network Connections` manager which should look like the image below:

![](images/network-connections.png)

Click on `Wired connection 1` and then click `Edit`. On the window that pops up next, click on the `IPv4 Settings` tab. In the `Method:` dropdown, select `Manual` and then click `Add` in the `Addresses` section. Set the IP address to `192.168.1.1` with a netmask of `24`. At this point, your window should look like the image below:

![](images/editing-wired-connection.png)

Click save, then disconnect and reconnect the Ethernet cable from your computer. Now you should be able to connect to the ZedBoard.

If the blue "Done" LED on the ZedBoard is not on, press the PS-RST button and wait a few seconds. If the light still does not turn on, turn off the board and unplug the power cable. Wait 20 seconds and try again. It is unlikely the ZedBoard will accept an SSH if this blue LED is not on.

Open a new terminal, and run the following to ssh into the ZedBoard's ARM core:
```bash
ssh root@192.168.1.5
```
The password at this stage is `root`. Now you're logged into Linux on the ZedBoard's ARM core. There are some default files in the home directory that we don't really use. The SD card is mounted at `/mnt/boot/`. If you go to this directory, you'll see all the files you copied over to the SD card.

## Not Connected?
Troubleshoot Ideas

Idea #1: No matching cipher was found   
Example: "Unable to negotiate with <IP Address> port <port #>: no matching cipher found. Their offer: \<Offer\>"  
Fix: Use the following instead of "ssh root@192.168.1.5"   
```bash 
ssh -oKexAlgorithms=+Offer root@192.168.1.5 #replace “Offer” with one of the prompted offers 
```
Idea #2: Wifi is enabled  
Fix: Disable Ubuntu Wifi

## Starting RISC-V Linux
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
./hpm_counters &
./multiplier -3 7
killall hpm_counters
while pgrep hpm_counters > /dev/null; do sleep 1; done
```
You should now see a file named `statistics.csv` that contains processor statistics collected while running `multiplier -3 7`.

### Shutting down RISC-V Linux
To shut down RISC-V Linux safely, you should use the `poweroff` command to make sure that all filesystem writes complete successfully, reducing the chances of filesystem corruption.