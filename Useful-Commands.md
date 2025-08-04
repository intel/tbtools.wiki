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

## Dump router DROM

This requires that the kernel supports exposing DROM through debugfs. If it does then you can run `tbdump` with `-R` option like:
```
# ./tbdump -r 1 -R -vv
0x0000 0x24 0x00 0xf1 0x91 0xf0 0x94 0xf3 0x3d $......=
0x0008 0x00 0x41 0x3b 0x61 0xa5 0x01 0x5e 0x00 .A;a..^.
0x0010 0x3d 0x00 0x15 0x00 0x01 0x01           =.....
  CRC8: 0x24 ✔
  UUID: 0x3df394f091f100
  CRC32: 0xa5613b41 ✔
  Version: 1 (Thunderbolt 3 Compatible)
0x0016 0x08 0x81 0x80 0x02 0x80 0x00 0x00 0x00 ........
  Lane 1 Adapter 0
    Dual Lane Adapter: 2
0x001e 0x08 0x82 0x90 0x01 0x80 0x00 0x00 0x00 ........
  Lane 2 Adapter 1
    Dual Lane Adapter: 1
0x0026 0x02 0xc3                               ..
  Unused Adapter 3
0x0028 0x02 0xc4                               ..
  Unused Adapter 4
0x002a 0x02 0xc5                               ..
  Unused Adapter 5
0x002c 0x0b 0x86 0x20 0x01 0x00 0x4b 0x00 0x00 .....K..
0x0034 0x00 0x00 0x00                          ...
  PCIe Upstream Adapter 6
    01.0
0x0037 0x03 0x87 0x80                          ...
  PCIe Downstream Adapter 7
    04.0
0x003a 0x05 0x88 0x50 0x40 0x00                ..P@.
  DisplayPort Adapter 8
0x003f 0x02 0xc9                               ..
  Unused Adapter 9
0x0041 0x02 0xca                               ..
  Unused Adapter 10
0x0043 0x05 0x8b 0x50 0x40 0x00                ..P@.
  DisplayPort Adapter 11
0x0048 0x11 0x01 0x43 0x61 0x6c 0x44 0x69 0x67 ..CalDig
0x0050 0x69 0x74 0x2c 0x20 0x49 0x6e 0x63 0x2e it,.Inc.
0x0058 0x00                                    .
  Vendor: CalDigit, Inc.
0x0059 0x12 0x02 0x54 0x42 0x33 0x2d 0x4d 0x69 ..TB3-Mi
0x0061 0x6e 0x69 0x44 0x6f 0x63 0x6b 0x2d 0x48 niDock-H
0x0069 0x4d 0x00                               M.
  Model: TB3-MiniDock-HM
```

# Tunneling

## Dump all tunnels in the domain
```
# tbtunnels -d 0
Domain 0 Route 0 Adapter 5 ⇔  Domain 0 Route 303 Adapter 13: DisplayPort
Domain 0 Route 0 Adapter 7 ⇔  Domain 0 Route 303 Adapter 5: DMA
Domain 0 Route 0 Adapter 9 ⇔  Domain 0 Route 3 Adapter 9: PCIe
Domain 0 Route 0 Adapter 13 ⇔  Domain 0 Route 3 Adapter 20: USB 3
Domain 0 Route 3 Adapter 10 ⇔  Domain 0 Route 303 Adapter 9: PCIe
Domain 0 Route 3 Adapter 21 ⇔  Domain 0 Route 303 Adapter 16: USB 3
```

## Enable PCIe tunnel

```
# tbauth -r 3
```

## Disable PCIe tunnel

This one only works on software connection manager based systems.

```
# tbauth -r 3 -D
```

You can figure out if de-authorization is supported by running following command

```
# tblist -Av
Domain 0
  Type: Domain
  Security Level: User
  Deauthorization: Yes
  IOMMU DMA protection: Yes
  ...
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

# Registers

## Dump USB4 version of a router
```
# tbget -r 0 ROUTER_CS_4.USB4\ Version
0x20
```

## Dump lane adapter capability for current link capabilities and status
```
# tbdump -r 0 -a 3 -N 2 -vv LANE_ADP_CS_0
0x0036 0x1c3c013e 0b00011100 00111100 00000001 00111110 .... LANE_ADP_CS_0  
  [00:07]       0x3e Next Capability Pointer
  [08:15]        0x1 Capability ID
  [16:19]        0xc Supported Link Speeds
  [20:21]        0x3 Supported Link Widths (SLW)
  [22:23]        0x0 Gen 4 Asymmetric Support (G4AS)
  [26:26]        0x1 CL0s Support
  [27:27]        0x1 CL1 Support
  [28:28]        0x1 CL2 Support
0x0037 0x10240c3c 0b00010000 00100100 00001100 00111100 .... LANE_ADP_CS_1  
  [00:03]        0xc Target Link Speed → Router shall attempt Gen 3 speed
  [04:05]        0x3 Target Link Width → Establish a Symmetric Link
  [06:07]        0x0 Target Asymmetric Link → Establish Symmetric Link
  [10:10]        0x1 CL0s Enable
  [11:11]        0x1 CL1 Enable
  [12:12]        0x0 CL2 Enable
  [14:14]        0x0 Lane Disable (LD)
  [15:15]        0x0 Lane Bonding (LB)
  [16:19]        0x4 Current Link Speed → Gen 3
  [20:25]        0x2 Negotiated Link Width → Symmetric Link (x2)
  [26:29]        0x4 Adapter State → Receiver in CL0s
  [30:30]        0x0 PM Secondary (PMS)
```

## Dump path configuration space of an adapter

Below we dump path configuration space of a host router PCIe downstream adapter.

```
# tbdump -r 0 -a 9 -p -vv 
0x0010 0x800e180d 0b10000000 00001110 00011000 00001101 .... PATH_CS_0      
  [00:06]        0xd Output HopID
  [11:16]        0x3 Output Adapter
  [17:23]        0x7 Path Credits Allocated
  [31:31]        0x1 Valid
0x0011 0x037ff301 0b00000011 01111111 11110011 00000001 .... PATH_CS_1      
  [00:03]        0x1 Weight
  [08:10]        0x3 Priority
  [12:22]      0x7ff Counter ID
  [23:23]        0x0 Counter Enable (CE)
  [24:24]        0x1 Ingress Flow Control Flag (IFC)
  [25:25]        0x1 Egress Flow Control Flag (EFC)
  [26:26]        0x0 Ingress Shared Buffering Enable Flag (ISE)
  [27:27]        0x0 Egress Shared Buffering Enable Flag (ESE)
  [28:28]        0x0 Pending Packets (PP)
```

# Tracing

## Merge `dmesg` and `tbtrace` output

Often it is useful to combine the kernel `dmesg` output with the `tbtrace` output to be able to follow more accurately what is being done by the kernel driver. For this purpose there is script that merges the logs. As an example following are run on the system under test:
```
# tbtrace disable
# tbtrace dump -vv > trace.out
# dmesg > dmesg.out
```

Then copy both `trace.out` and `dmesg.out` to the host system (or use them directly if it is the same as your system under test) and then merge the logs:
```
$ cd tbtools
$ scripts/merge-logs.py dmesg.out trace.out > merged.out
```

You can then open `merged.out` in your favorite editor and inspect the combined logs.

## Generate HTML trace output

You can generate HTML output like:
```
# tbtrace dump -H -vv > trace.html
```

Then open `trace.html` in your browser.

# Receiver Lane Margining

## Run lane margining on a host router downstream facing port

```
# tbmargin -r 0 -a 3
Hardware margining         : No
Software margining         : Yes
Multi-lane margining       : Yes
Time margining             : Yes
Maximum voltage offset     : 148 mV
Voltage margin steps       : 53
Independent voltage margins: Yes (either)
Destructive time margining : No
Maximum time offset        : 0.45 UI
Time margin steps          : 17

Running software voltage margining
Lane 0 margin errors : 0
Lane 0 margin errors : 0

Running software time margining
Lane 0 margin errors : 0
Lane 0 margin errors : 0
```

## Run receiver lane margining on a retimer Type-C connector facing port

```
# tbmargin -r 3 -a 1 -i 3
Hardware margining         : Yes
Software margining         : No
Multi-lane margining       : No
Time margining             : Yes
Maximum voltage offset     : 200 mV
Voltage margin steps       : 116
Independent voltage margins: Yes (both)
Destructive time margining : No
Maximum time offset        : 0.5 UI
Time margin steps          : 31

Running hardware voltage margining
Lane 0 low   margin : 144.83 mV
Lane 0 high  margin : 155.17 mV
Lane 1 low   margin : 158.62 mV
Lane 1 high  margin : 162.07 mV

Running hardware time margining
Lane 0 left  margin :   0.42 UI 
Lane 0 right margin :   0.35 UI 
Lane 1 left  margin :   0.35 UI 
Lane 1 right margin :   0.35 UI 
```

# Chrome

## Put the Chromebook USB Type-C port into USB4 mode

On Chromebooks the PD (Power Delivery) controller is controlled through the kernel instead of firmware and by default the ports are in native USB mode so plugging in Thunderbolt/USB4 device only brings up USB 2 lines. The following command can be used to switch the mode to be USB4 so that the connected device works fully.

```
# tbpd -r 0 -a 1 -m usb4
Domain 0 Route 0 Adapter 1: entered USB4
```