# Devices

## List devices (routers) and their related information

```
# tblist -v
Domain 0 Route 0: 8087:7eb2 Intel Gen14
  Type: Router
  UUID: 844d8780-80c9-2c2e-ffff-ffffffffffff
  Generation: USB4

Domain 0 Route 3: 005a:de40 Other World Computing Thunderbolt Hub
  Type: Router
  Speed (Rx/Tx): 40/40 Gb/s
  Authorized: No
  UUID: d9178780-0055-a9a8-ffff-ffffffffffff
  Generation: USB4
  NVM version: 27.0
```

## List all devices, including other hosts and retimers

```
# tblist -A
Domain 0
Domain 0 Route 0: 8087:7eb2 Intel Gen14
Domain 0 Route 0 Adapter 3 Index 1: 8087:0d9c
Domain 0 Route 3: 005a:de40 Other World Computing Thunderbolt Hub
Domain 0 Route 3 Adapter 1 Index 3: 8087:0d9c
```

You can also use here `-v` to get verbose output, including NVM version of the retimers.

# Tunneling

## Enable PCIe tunnel

```
# tbauth -r 3
```

## Disable PCIe tunnel

This one only works on software connection manager based systems.

```
# tbauth -r 3 -D
```

## Dump status of DisplayPort tunnels

There is a helper script that extracts the most useful information about DisplayPort tunnels.

```
# /usr/share/tbtools/scripts/tb-bandwidth.sh 
[Thunderbolt/USB4 Info]:
TBHost0:
	Adapter:DP IN-5
		Tunnel    : active
		DPBWMode  : enabled
		Group     : 0x1
		Estimated : 34.50 Gb/s
		Requested : 4.50 Gb/s
		Allocated : 4.50 Gb/s
		Link Rate : RBR(1.62 Gb/s)
		Lane Count: 4
	Adapter:DP IN-6
		Tunnel    : inactive

[Display Info]:
	CONNECTOR:260:DP-2: connected
		Resolution: 1920x1080
		BPP       : 30
		Frequency : 60Hz
		Encoder   : [ENCODER:259:DDITC1/PHYTC1]
```

## Dump status of all adapters

The following shows all router adapters, including protocol adapters and if they are enabled (e.g they are used for tunneling) their state.

```
# tbadapters -r 0
 1: Lane 0                        CLd       
 2: Lane 1                        CLd       
 3: Lane 0                        CL0s Rx   
 4: Lane 1                        CL0s Rx   
 5: DisplayPort IN                Enabled   
 6: DisplayPort IN                Disabled  
 7: Host Interface (upstream)     Unknown   
 8: PCIe Down                     Disabled  
 9: PCIe Down                     L1        
10: Not implemented
11: Not implemented
12: USB 3 Down                    Disabled  
13: USB 3 Down                    RxDetect  
```
Here we can see that there is one device connected to adapters `3` and `4`, the link is in CL0s low power state. There is also DisplayPort tunneled from DisplayPort IN adapter `5`, PCIe tunneled from PCIe downstream adapter `9` (the PCIe link is in L1 low power state), and USB 3.x is tunneled from USB 3.x downstream adapter `13` (the link is in RxDetect).