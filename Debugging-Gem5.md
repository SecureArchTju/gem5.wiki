## Debugging gem5 using gdb

Compiling gem5.debug

    gem5$ scons build/ARM/gem5.debug

Debugging using gdb

    gem5$ gdb build/ARM/gem5.debug
    ...
    (gdb) b main
    (gdb) run configs/example/se.py


## Debugging gem5 python script using pdb

    gem5$ build/ARM/gem5.debug --pdb configs/example/se.py

## Using debug options to trace gem5

By reviewing gem5 code, you can see some code like

    DPRINTF(MinorMem, "Completing fault from DTLB access: %s\n",
           response->fault->name());

If you run gem5 using option `--debug-flags=MinorMem`, gem5 will print all information about flag "MinorMem".

Run

    gem5$ build/ARM/gem5.debug --debug-help

to get all flags.

## Useful gdb command

bt