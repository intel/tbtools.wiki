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