1.  [[Configure Pica8 switch to use RESTCONF API|Pica8-RestConf]] (it is a prerequisite for OpenNAC API)
1.  Make minimum set of physical connections on HP switch
    1.  Connect at least one endpoint/host to the OpenFlow controlled ports.
    1.  Connect a WAN connection (allowing endpoints to connect to devices outside their LAN) to one of the OpenFlow controlled ports.
    1.  Connect an OpenFlow control connection to the port configured for OpenFlow control.
1.  Now you need to configure OpenNAC parameters on the [SDN Developer Lab](http://sdn-developer.elbrys.com)
    1. On [SDN Developer Lab](sdn-developer.elbrys.com), you need to add the switch on the Devices table (if you already added the device then you do not need to add it again, just double check the values and then 'Reconnect Device').
        1. On the Devices table click Add Device
        1. Enter the values about your device from following table (see below table on how to obtain these values), when complete click save.

        | ODL-S Add Device Field        | Value To Enter           |
        | ----------------------------- |--------------------------|
        | Friendly Name                 | Enter a string that will mean something to you.  (e.g. MyHPSwitch)|
        | Local IPv4 Address            | **LOCAL-IP** |
        | Local MAC                     | **LOCAL-MAC** |
        | Gateway IP Address            | **GW-IP** |
        | Gateway Mask                  | **GW-MASK** |
        | Gateway MAC                   | **GW-MAC** |
        | PORTS                         | **PORTS** |
        | WAN PORT                      | **WAN-PORT** |
        | Datapath Id                   | **DPID** |

1.  On an endpoint connected to the Pica8-enabled switch, print the route table and in the output, on the line with a destination of 'default' collect the IP Address for Gateway (call this **GW-IP**).

    ```bash
    route
    ```
1.  On an endpoint connected to the Pica8-enabled switch, obtain the MAC address for GW-IP using arp command (call this **GW-MAC**).  

    ```bash
    arp -a 10.0.2.2
    ```
1. [[Verify or reconnect switch|Verify or Reconnect Switch]]
