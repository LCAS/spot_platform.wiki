Spot has many networks

# Connecting to the L-CAS Spot Backpack

## Connecting via UoL - Research wifi
Spot's NUC is connected to the UoL - Research network so you can connect to it directly.

## Connecting via Spot AP
Spot broadcasts its own wifi network, you can then connect to the network using the credentials in the Teams channel

# IP Leases
Spot does not run DHCP on the ethernet network, so we need to assign IP addresses to each network connected device manually

| IP             | Device Name          |
| -------------- | -------------------- |
| _192.168.50.1_ | _Do not allocate!_   |
| 192.168.50.3   | Spot Base/Gateway    |
| 192.168.50.5   | Spot NUC             |
| 192.168.50.6   | Spare Payload        |