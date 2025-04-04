Welcome to the spot_platform wiki! I will be adding to this section later information about other things not just the containers.

## Connecting via UoL - Research wifi
Spot's NUC is connected to the `UoL - Research` network so you can connect to it directly.

Use the following command to connect to the host machine from the Research wifi network:
```
ssh spot-research
```

## Connecting via Spot AP
Spot broadcasts its own wifi network, you can then connect to the network using the credentials in the Teams channel.

Once you have connected to the network you must use port `20022` to access the NUC. You can also use `-L` to forward ports of services to your local machine as the following.

```
ssh -p 20022 -L 15801:5801 spot@192.168.80.3
```

Or if you have configured your ssh config as above, you can use the command

```
ssh spot
```

And as long as you have nothing running on the port you have forwarded locally you can connect to the service in your browser.
