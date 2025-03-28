Spot has many networks on-board the following are the ones that we are concerned with:

- **'Connected Peer'** — This is the network for connecting things such as NUCs and LIDARs on top of the dog, this is exposed through the [GXP module](gxp-module). It has the subnet of 192.168.50.1/24
- **Wifi AP** - This is the way we run Spot usually, this is where Spot creates its own Wifi network (e.g. `spot-bd-sn123456`). It has the subnet of 192.168.80.1/24
- **Wifi Client** - You can configure the Spot base to join another network, such as the `UoL - Research` network. We are not currently using this and making use of the NUC's built in wifi to connect to the University network, as this means we do not need to make changes between on/off campus use.

# Connecting to the L-CAS Spot Backpack

We are running the following services:
| Service     | Port | Type  |
| ----------- | ---- | ----- |
| Zenoh       | 7447 | tcp   |
| noVNC       | 5801 | http  |
| Code Server | 9999 | https |
| Filebrowser | 8080 | http  |

## Connecting via UoL - Research wifi
Spot's NUC is connected to the `UoL - Research` network so you can connect to it directly.

Use the following command to connect to the host machine from the Research wifi network:
```
ssh <user>@10.247.0.0
```


## Connecting via Spot AP
Spot broadcasts its own wifi network, you can then connect to the network using the credentials in the Teams channel.

Once you have connected to the network you must use port `20022` to access the NUC. You can also use `-L` to forward ports of services to your local machine as the following.

```
ssh -p 20022 -L 5801:5801 spot@192.168.80.3
```

And as long as you have nothing running on the port you have forwarded locally you can connect to the service in your browser.

# IP Leases
Spot does not run DHCP on the ethernet network, so we need to assign IP addresses to each network connected device manually.

| IP             | Device Name          |
| -------------- | -------------------- |
| _192.168.50.1_ | _Do not allocate!_   |
| 192.168.50.3   | Spot Base/Gateway    |
| 192.168.50.5   | Spot NUC             |
| 192.168.50.6   | Spare Payload        |