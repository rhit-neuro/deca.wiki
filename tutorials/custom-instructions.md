# Custom Instructions Guide

Custom instructions are necessary in order to use a custom accelerator. There are 4 custom instructions built into the RISC-V instruction set architecture: `custom0`, `custom1`, `custom2`, `custom3`. This allows you to build a Rocket Chip with up to 4 custom accelerators at the same time.

## RISC-V custom instruction format
| ![](../images/risc-v-instruction-format.png) |
|:--:|
| RISC-V Custom Instruction Format |

The image above shows the instruction format of a RISC-V custom instruction. The first seven bits (6-0) are the opcode which specifies which accelerator to use. The table below shows the mapping of instruction pneumonic to opcode for all 4 custom instructions:

| Pneumonic | Opcode |
| :--- | :--- |
| `custom0` | `0b0001011` |
| `custom1` | `0b0101011` |
| `custom2` | `0b1011011` |
| `custom3` | `0b1111011` |

The next five bits (11-7) represent the instruction's destination register `rd`. `rd` is the register where this instruction's result will be written.

Bits 19-15 and 24-20 hold the register numbers for the first and second source registers respectively.

The three individual bits 14, 13, and 12 are each boolean values representing whether or not a register should be used. `xd` corresponds to `rd`, `xs1` corresponds to `rs1`, and `xs2` corresponds to `rs2`. For example, if `xs2` is set to `0`, this indicates that register `rs2` is not used by this instruction and that the value in register `rs2` should not be loaded.

The last seven bits (31-25) are the instruction's function code. Function codes are, in a sense, arbitrary. The designer of the instruction's corresponding accelerator should define what each function code does. Function codes allow a single accelerator to perform many different operations.

## Using custom instructions
It is easiest to learn how to use custom instructions from analyzing an example.
It is important to make sure [`xcustom.h`](https://github.com/IBM/rocc-software/blob/baae5c25acccf3b6c16db9f0041d9c2c980b27f0/src/xcustom.h) is downloaded and available to your code. `xcustom.h` does most of the work in setting up custom instructions. The following two blocks of code utilized a custom accelerator that simply multiplied two integers. We'll analyze each important line of code.

#### multiplier.h
This header file defines a function-like interface that can be used in C files to call an accelerator.
```C
#include "xcustom.h"

#define FUNCT_DO_MULT 0

#define doMult(rocc_rd, rocc_rs1, rocc_rs2) \
    ROCC_INSTRUCTION(0, rocc_rd, rocc_rs1, rocc_rs2, FUNCT_DO_MULT)
```
`#include "xcustom.h"` is required and allows us to use its `ROCC_INSTRUCTION` macro.

`#define FUNCT_DO_MULT 0` simply gives a name to the function code we're using to tell the accelerator to multiply two integers.

```C
#define doMult(rocc_rd, rocc_rs1, rocc_rs2) \
    ROCC_INSTRUCTION(0, rocc_rd, rocc_rs1, rocc_rs2, FUNCT_DO_MULT)
```
`doMult` is the name of our function-like macro that makes it easier to use the `ROCC_INSTRUCTION` macro. `doMult` takes three arguments: `rocc_rd`, `rocc_rs1`, `rocc_rs2`. Each of these arguments are the name of a variable whose value will be passed in the corresponding RoCC register. We'll go over an example of this in `multiplier.c`. The first argument to the `ROCC_INSTRUCTION` macro specifies which custom instruction to use (0-3). The last argument to the `ROCC_INSTRUCTION` macro is the function code. The middle three arguments are exactly the same as those in `doMult`.


#### multiplier.c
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
`#include "multiplier.h"` is required to include our `doMult` macro.

`int num1, num2, result;` declares the variables we will use with the `doMult` macro.

`doMult(result, num1, num2);` uses the `ROCC_INSTRUCTION` macro to actually interact with our multiplier accelerator. You must use variable **names** with this type of macro. Using pointers or literals will not work