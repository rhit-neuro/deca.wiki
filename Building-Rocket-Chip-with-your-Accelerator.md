# Building Rocket Chip with your Accelerator

Do all of these commands inside of the [rocket-chip-env](https://github.com/rhit-neuro/deca-docker/tree/master/rocket-chip-env) docker image.

## Installing your accelerator
Now executing the following will "install" custom accelerators into the `rocket-chip`:
```bash
cd scripts
./install-symlinks.sh
cd ..
```
If you make changes to your accelerators, you'll need to "reinstall" your accelerators with:
```bash
cd scripts
./uninstall-symlinks.sh
./install-symlinks.sh
cd ..
```
## Building the Rocket Chip with LUTROM Accelerator
When you're ready to build a new `rocket-chip` with the LUTROM accelerator, run the following commands:
```bash
cd /project/fpga-zynq/zedboard/
make rocket CONFIG=ZynqFPGALUTROMAcceleratorConfig ROCKETCHIP_ADDONS=accelerators
make project CONFIG=ZynqFPGALUTROMAcceleratorConfig ROCKETCHIP_ADDONS=accelerators
make CONFIG=ZynqFPGALUTROMAcceleratorConfig ROCKETCHIP_ADDONS=accelerators
```
When you make changes to the LUTROM accelerator, remember to "reinstall" your accelerator as mentioned in the previous section and then rerun the above 3 `make` commands.

## Building the Rocket Chip with a Custom Accelerator
If you want to build a custom accelerator rather than the LUTROM, run the following commands:
```bash
# replace ZynqFPGAMyAcceleratorConfig with the name of your config
# the configs are located in the following file:
# https://github.com/rhit-neuro/deca/blob/master/rocc/zynq/ZynqConfigs.scala
# if you followed the style in the README's, you'll just replace
# MyAccelerator with the name of your accelerator
cd /project/fpga-zynq/zedboard/
make rocket CONFIG=ZynqFPGAMyAcceleratorConfig ROCKETCHIP_ADDONS=accelerators
make project CONFIG=ZynqFPGAMyAcceleratorConfig ROCKETCHIP_ADDONS=accelerators
make CONFIG=ZynqFPGAMyAcceleratorConfig ROCKETCHIP_ADDONS=accelerators
```
If you make changes to your custom accelerator, remember to "reinstall" your accelerator as mentioned in the previous section and then rerun the above 3 `make` commands.