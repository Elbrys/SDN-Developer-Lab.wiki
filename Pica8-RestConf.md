1.  Console or ssh to the Pica8 enabled switch
    1.  Configure the OpenFlow controller to be the SDN Developer Lab's controller
    ```bash
    ovs-vsctl set-controller BRIDGE tcp:IP:OFPORT
    ```
    1.  BRDIGE is the name of the OVS bridge you want controlled by SDN Developer Lab
    1.  IP and OFPORT can be found on the SDN Controller table of [SDN Developer Lab](http://sdn-developer.elbrys.com)
1. You switch is now connected to your SDN Developer Lab's controller and you may begin using the RESTCONF API.