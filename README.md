### NanoPI R6S eth performance tuning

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
      - service enable cpugov
      - service enable rps-big-cores
4. Add the following to /etc/sysupgrade.conf for it to survive attended sysupgrades.  
```
/etc/init.d/cpugov
/etc/init.d/rps-big-cores
/etc/rc.d/S99rps-big-cores
/etc/rc.d/S95cpugov
```  

> [!WARNING]
> You need to have Packet Steering Disabled as the script will handle everything. Do not use irqbalance.

