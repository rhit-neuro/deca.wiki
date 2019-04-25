# Chisel
Chisel is an open-source hardware construction language developed at UC Berkeley. It is a scala embedded language that uses sbt to compile.

### Helpful Sources
You can find information about Chisel [here](https://chisel.eecs.berkeley.edu/).

To familiarzie yourself with chisel, complete the chisel [tutorials](https://github.com/ucb-bar/chisel-tutorial.git).

Some more useful websites:
1. [chisel cheatsheet](https://chisel.eecs.berkeley.edu/doc/chisel-cheatsheet3.pdf)
2. [Chisel API](https://chisel.eecs.berkeley.edu/api/latest/index.html)
3. [Q & A](https://github.com/freechipsproject/chisel3/wiki/Cookbook#how-do-i-create-a-vec-of-bools-from-a-uint)
4. [ROM and MEM in Chisel](https://github.com/freechipsproject/chisel3/wiki/Memories)
5. [Getting started](https://chisel.eecs.berkeley.edu/2.0.6/chisel-getting-started.pdf)
6. [chisel tutorial github wiki](https://github.com/ucb-bar/chisel-tutorial/wiki)

### Chisel Tips

1. To specify which class is the top module, do:
```scala
    object [top module name] extends App {
        chisel3.Driver.execute(args, () => new lut)
    }
```

Note: This is not necessary

2. You can use printf statements in Chisel. This works similar to the c printf statements where the first argument is the statement to be printed (inside quotation marks) and the following arguments are the variables you want to print out if you specified it in the print statement. These statements are useful when you move onto the verilator testing stage. An example:
```scala
printf("I want to print out the count: %x",count)
```
3. Chisel does not use `;`'s to terminate statements.
4. Watch the difference between `:=` and `=`, any time you have previously defined something and need to update the value, use `:=`
5. Most things in scala is not "updatable", like you cannot assign a wire to something and then later assign the same wire to something else
6. You are not allowed to use things you are familiar with like if statements. Use `when`, `.elsewhen`, `.otherwise` (watch the dot before elsewhen and otherwise). You are however allowed to use for loops which makes assigning arrays of registers easier
7. Everything in chisel is defined by clock cycles, you do not need clk or reset in your io, but besure to use RegInit when defining a register so it knows what the initial value is for a reg
8. When you are looking things up, be careful with old code. Chisel have changed quite a bit since chisel to chisel3 and is still changing. You can get a good idea from the websites, but you gonna have to look up the syntax and whatnot to get it to work.
9. Google is your friend, 80% of the time

### Chisel Dependencies
In order to test chisel modules, `sbt` is required. `sbt` is included in the [rocket-chip-env](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker/tree/master/rocket-chip-env) docker image. Go to the [deca-docker](https://ada.csse.rose-hulman.edu/neuroprocessor-group/deca-docker) repository for information on how to get and use the docker image.