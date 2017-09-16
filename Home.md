# WHB04B-6 driver implementation notes 

* [detailed documentation](https://github.com/rubienr/machinekit/tree/feature-xhc-whb04b-6/src/hal/user_comps/xhc-whb04b-6)

* compile & run

`~/machinekit/src$ make ../bin/xhc-whb04b-6 && ../bin/xhc-whb04b-6`

* start machinekit
```
~$ source scripts/rip_environment
~$ machinekit -k <your:config.ini>
```

### Issues
[libgcc_s.so.1 must be installed for pthread_cancel to work](https://groups.google.com/forum/#!msg/machinekit/OvxRsCF3auI/DPNW_fc4BQAJ)

### Notes
[XHC-HB04 wireless MPG pendant LinuxCNC HAL module](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?Using_A_XHC-HB04_Wireless_MPG_Pendant)