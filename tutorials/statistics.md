
**Easy Mode**

In order to get the statistic collection functional, you need to make a change to riscv pk. Look at "Changing the HPMs" for the process.

After making those changes, the processor collection should be fully functional on the rocketchip implementation. 

https://ada.csse.rose-hulman.edu/neuroprocessor-group/statistics-gathering has the necessary code for collecting statistics, and the instructions to follow in order to get them up and running.

**More in-depth**

The statistics collection is a program that is run in parallel with the benchmark that is collecting info on (the '&' in ./hpm_counters & represents running the counters in the background). It periodically takes readings of the Hardware Performance Monitors (HPMs) that exist in rocket chip, and saves their periodic readings as a .csv file. These counters keep track of many different processor elements (which can be found in /default_hpm_values.txt). These counters are then killed when the benchmark is done running

Starting at the main, the program opens up and overwrites a file named "statistics.csv" in the directory of hpm_counters. Following that, the program checks to see if there were any additional command line arguments, and if so, will simply record the statistics a single time (when the counters are killed). If you are concerned with overhead, adding any kind of command line argument will reduce the amount of instructions the HPM counter runs.

If you don't give any command line arguments, the program instead will periodically handle the statistics. The value SLEEP_TIME_US will determine how long it waits between reading (by default it is 100000 us or 100 ms).

Then, in handle_stats, the program will read the register of all the performance counters. As it is currently, all 32 registers are read and printed to the output file. If you want to change the number of registers being read, both comment out/add more READ_CTR lines (with register name in parens) and change the NUM_COUNTERS constant to the number of counters used. I don't recommend changing the number of counters read as it can cause instability.

In READ_CTR the performance counter is read and the difference between it and the initial number are stored in the .csv file. The initial value should be 0 and the subsequent values greater than 0. The first three columns should represent your "x axis" data (cycles passed, instructions retired, or time passed). The values of the remaining columns are in default_hpm_values.txt.

**Changing the HPMs**


https://static.dev.sifive.com/U54-MC-RVCoreIP.pdf#page=15 

This link contains the information on how to configure the HPM values to change which statistics are recorded in which register. Section 3.11 and table 3.2 have the necessary information. In order to change these value, you need to modify the linux boot loader.

firesim-software/riscv-pk/machine/minit.c is the file that needs to be changed. Specifically, the following code needs to be added to mstatus_init() 

```
// Set the HPM event selectors as desired for your specific micro-architecture
write_csr(mhpmevent3,     0b00000000000000000000000100000000);
write_csr(mhpmevent4,     0b00000000000000000000001000000000);
write_csr(mhpmevent5,     0b00000000000000000000010000000000);
write_csr(mhpmevent6,     0b00000000000000000000100000000000);
write_csr(mhpmevent7,     0b00000000000000000001000000000000);
write_csr(mhpmevent8,     0b00000000000000000010000000000000);
write_csr(mhpmevent9,     0b00000000000000000100000000000000);
write_csr(mhpmevent10,    0b00000000000000001000000000000000);
write_csr(mhpmevent11,    0b00000000000000010000000000000000);
write_csr(mhpmevent12,    0b00000000000000100000000000000000);
write_csr(mhpmevent13,    0b00000000000001000000000000000000);
write_csr(mhpmevent14,    0b00000000000110000000000000000000);
write_csr(mhpmevent15,    0b00000011111000000000000000000000);
write_csr(mhpmevent16,    0b00000000000000000000000100000001);
write_csr(mhpmevent17,    0b00000000000000000000001000000001);
write_csr(mhpmevent18,    0b00000000000000000000010000000001);
write_csr(mhpmevent19,    0b00000000000000000000100000000001);
write_csr(mhpmevent20,    0b00000000000000000001000000000001);
write_csr(mhpmevent21,    0b00000000000000000010000000000001);
write_csr(mhpmevent22,    0b00000000000000000100000000000001);
write_csr(mhpmevent23,    0b00000000000000001000000000000001);
write_csr(mhpmevent24,    0b00000000000000010000000000000001);
write_csr(mhpmevent25,    0b00000000000000100000000000000001);
write_csr(mhpmevent26,    0b00000000000001000000000000000001);
write_csr(mhpmevent27,    0b00000000000000000000000100000010);
write_csr(mhpmevent28,    0b00000000000000000000001000000010);
write_csr(mhpmevent29,    0b00000000000000000000010000000010);
write_csr(mhpmevent30,    0b00000000000000000000100000000010);
write_csr(mhpmevent31,    0b00000000000000000001000000000010);
```

After adding the code, follow the instructions in the Multiplier tutorial under the linux section to recompile it. 

If you want to change which HPM records what, change these binary numbers, setting the bits high for what you want to record. For example, if you want HPM 16 to record both Load-use interlock AND Long-latency interlock, you would change
`write_csr(mhpmevent16,    0b00000000000000000000000100000001);`
to
`write_csr(mhpmevent16,    0b00000000000000000000001100000001);`

