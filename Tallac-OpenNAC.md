This page describes how to configure to use OpenNAC API with Tallac AP.

### Configure Tallac AP To Use OpenNAC API

The Elbrys SDN Developer Lab implements Tallac's OFNM protocol so that once you [[Configure Tallac AP for RestConf API|Tallac-RestConf]] the SDN Developer Lab will communicate with the Tallac AP and auto-configure the OpenNAC API for the Tallac AP.

### Test OpenNAC Connection
 
1. Check out our first sdn sample application here:  https://github.com/Elbrys/FirstSdnApp
1. Test your AP with SDN Developer Lab by trying out each application in the SDN Developer Lab Sample Applications Github repository.  Do this sequentially as they increase in complexity the OpenFlow features they exercise on your switch.
1. You will need 'git' installed on your software development machine (your laptop/pc)
1. Clone the SDN Developer Lab Sample Applications Github repository
    
    ```bash
    git clone https://github.com/Elbrys/OpenNAC-API-Samples.git
    ```
1. Change directories into OpenNAC-API-Samples

    ```bash
    cd OpenNAC-API-Samples
    ```
1. Execute each application in turn. All applications implement the -h flag to provide help.

    ```bash
    python app1.py --id ID --secret SECRET --switch DPID --server IP --port REST
    python app2.py --id ID --secret SECRET --switch DPID --server IP --port REST
    python app3.py --id ID --secret SECRET --switch DPID --server IP --port REST
    python app4.py --id ID --secret SECRET --server IP --port REST DPID [DPID ...]
    ```
    1. ID and SECRET are on the SDN Applications table on [SDN Developer Lab](http://sdn-developer.elbrys.com/)
    1. IP and RESTPORT are on the SDN Controller table on [SDN Developer Lab](http://sdn-developer.elbrys.com/)
    1. DPID is on the Devices table on [SDN Developer Lab](http://sdn-developer.elbrys.com/) (note: for Tallac AP you use a VNET ID in place of DPID.  See [[Obtain Tallac AP VNET ID|Tallac-AP-VNET-ID]]
1. Once you have run the test applications you can now write an SDN Application to target this AP (remember the **DPID** (vnet id) because you will need this when your write/run your SDN application).