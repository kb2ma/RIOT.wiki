Use the approaches below to show memory use for an executable.

In the examples below, we compile the gcoap example app for samr21-xpro.

# Flash Storage
The command below shows the full executable size as well as the size of compiled modules. You likely will want to focus in on a subset of the modules.
```
$ DEVELHELP=0 BOARD=samr21-xpro make clean all info-objsize
```

The command below further breaks down flash use to show the size of individual functions.
```
arm-none-eabi-nm -Sn -t d bin/samr21-xpro/gcoap_example.elf
```

# RAM Use
Use the `ps` CLI command to show allocated memory per thread stack as well as memory used.