This page discusses how to use your [Tallac WiFi Access point](https://www.tallac.com) with the OpenNAC API of the Elbrys SDN Developer Lab.

You will learn how to:

1. [[Configure the Elbrys SDN Developer Lab as your device's OpenFlow controller|Tallac-RestConf]]
1. Configure the SDN Developer Lab's OpenNAC API for your device.  
1. Configure the SDN Developer Lab's sample applications for use with your device.

### Pre-requisites
1. SDN Developer Lab account:  You can create one for free by signing up here: https://sdn-developer.elbrys.com
1. Running controller: On your [SDN Developer Lab](https://sdn-developer.elbrys.com) you will need to select and start your ODL controller.  Once started you will see your SDN Controller's IP address, OpenFlow port and REST port.


### Configure the SDN Developer Lab's OpenNAC API for Tallac AP
Tallac and Elbrys have partnered and developed a protocol so that this step is automatically taken care of for you.  There is nothing you need to do.
 
### Test Tallac Connection With Samples
1. Your Tallac AP is now connected to SDN Developer Portal.  You may now write an SDN Application to target this AP.  
    1. Check out our first sdn sample application here:  https://github.com/Elbrys/FirstSdnApp
    1. For a Tallac AP the switch id is the VNET identifier for the VNET you create via the [Tallac cloud management GUI](https://cloud.tallac.com).
         1.  In the [Tallac cloud management GUI](https://cloud.tallac.com) on the left side, near the bottom, select "Developer Docs"
         1.  On the developer docs page, enter your Tallac username and password and select 'Get Token' to obtain a token
         1.  On the developer docs page, select 'Network Services' to see available commands
         1.  Select GET api/service_provider/network_services
         1.  You will be returned a list of the VNETs you have created in Tallac cloud management GUI.  Find the entry for the VNET to which you want to connect your SDN application.

        ```

         {
         "id": 1095,
         "vnet_id": "/virtual-network/1033394176966106949932",
         "venue_id": 158,
         "venue_name": "SDN App Test Site",
         "tenant_id": 186,
         "tenant_org_name": "SDN App Test Customer",
         "nas_id_format": null,
         "ssid": "AlexTest",
         "hidden": false,
         "brokered": false,
         "security": "plain-text",
         "path_id": "1064757635676517032494",
         "bandwidth_cap_up": 0,
         "bandwidth_cap_down": 0
         },

        ```

        1.  In the VNET copy the number (and the number only) from the vnet_id entry and use this as the value for 'switch id' on the example SDN application.  In the example above this would be:  1033394176966106949932
    1. When your application is active the Tallac AP will appear on your 'Switches' table in your [SDN Developer Lab](http://sdn-developer.elbrys.com).  When your application is not active the Tallac AP will no longer appear.
1. Test your AP with SDN Developer Lab by trying out each application in the SDN Developer Lab Sample Applications Github repository.  Do this sequentially as they increase in complexity the OpenFlow features they exercise on your switch.
    1. You will need 'git' installed on your software development machine (your laptop/pc)
    1. Clone the SDN Developer Lab Sample Applications Github repository
        1. ```git clone https://github.com/Elbrys/OpenNAC-API-Samples.git```
    1. Change directories into OpenNAC-API-Samples

        ```bash
        cd OpenNAC-API-Samples
        ```
    1. Execute each application in turn
        1. `python app1.py --id <your app id> --secret <your app secret> --switch <your switch's dpid or vnet id> --server <IP address> --port <REST API port>`
            1. You can obtain your ODL-S app id, secret, ip address, REST API port and switch id from your [SDN Developer Lab](http://sdn-developer.elbrys.com/)
1. Once you have run the test applications you can now write an SDN Application to target this AP (remember the **DPID** (vnet id) because you will need this when your write/run your SDN application).