# NanoPI R6S eth performance tuning

## Description

A script that pins RPS processing to big cores on the NanoPI R6S for better performance in SQM using the cake queueing discipline, with the piece of cake queue setup script. 

> [!NOTE]
> This attempts to solve the issue with the ARM big.LITTLE architecture and how OpenWRT by default handles RPS.

## Installing it on the R6S

1. Put the cpugov script at the location: /etc/init.d/cpugov
2. Put the rps-big-cores script at the location: /etc/init.d/rps-big-cores
3. Enable both scripts by using either LUCI or the terminal via SSH
    - LUCI
      - System -> Startup -> Initscripts 
    - Terminal
      - service cpugov enable
      - service rps-big-cores enable
4. Add the following to /etc/sysupgrade.conf for it to survive attended sysupgrades.  
```
/etc/init.d/cpugov
/etc/init.d/rps-big-cores
/etc/rc.d/S99rps-big-cores
/etc/rc.d/S95cpugov
```  

> [!WARNING]
> You need to have Packet Steering Disabled as the script will handle everything. Do not use irqbalance.

## Checking if the scripts working correctly

Check if cpugov is set by typing: `cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`  
It should return:
```
performance
performance
performance
performance
performance
performance
performance
performance
```

Check if rps-big-cores is set correctly by typing: `cat /sys/class/net/eth1/queues/rx-*/rps_cpus`  
It should return: `f0`
