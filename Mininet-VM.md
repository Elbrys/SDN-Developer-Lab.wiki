This page describes how to get our custom virtual machine image that provides tools to quickly get Mininet running and connected to your SDN Developer Lab.

1.  Be sure you meet the [[Prerequisites|Prerequisites]]
1.  On your computer:
    1.  Go to your SDN Developer Lab page and look at the 'SDN Controller' table.  In the header collect this information [you must have a controller in the running state otherwise this information will appear as '?']:
        1.  IP Address
        1.  REST API Port
        1.  OpenFlow Port
    1. On Developer Lab Page scroll down to the 'SDN Applications' table.  In the header collect this information [you must have a controller in the running state otherwise this information will appear as '?']:
        1.  SDN App ID
        1.  SDN App Secret
    1. On Developer Lab page scroll down to the 'Devices' table.  In the header click the link 'Download Mininet VM'.  This is a large file, it will take some time to download.
    1. Once the Mininet VM has completed downloading you will have a .OVA file in your downloads folder.
    1. Copy the .OVA file to a safe location such as where you store your documents.  Remember the location.
    1. Open VirtualBox
        1.  Select File:Import Appliance
        1.  Browse to the .OVA file and select it
        1.  Highlight the newly imported virtual machine named: Elbrys SDN Developer Portal Virtual Switch
        1.  Select 'Start'
        1.  A new terminal window will open and you will see the virtual machine starting
    1. In the running virtual machine
        1.  Login with mininet as the username and mininet as the password.
        1.  Once logged in, go into the FirstSdnApp directory:
   
        ```bash
        cd FirstSdnApp
        ```
        1.  Update the source code to be sure it is up to date.

        ```bash
        git pull
        ```

        1.  Become super user

        ```bash
        sudo su
        ```
        1.  Run the FirstSwitch.py application providing it with the required set of flags (be sure you are superuser, the prompt should be a # not a >)

        ```bash
        python FirstSwitch.py --id _**SDN App Id**_ --server _**Controller IP Address**_ --port <Controller OpenFlow Port>
        ```
        * Where:
            * _**SDN App Id**_:  SDN App Id found in the header of the 'SDN Applications' table on the [SDN Developer Lab](http://sdn-developer.elbrys.com) screen.
            * _**Controller IP Address**_:  IP Address of controller found in the 'SDN Controller' table on the [SDN Developer Lab](http://sdn-developer.elbrys.com) screen.
            * _**Controller OpenFlow Port**_:  TCP port number that the controller is listening on for OpenFlow connections.  It is found in the 'SDN Controller' table on the [SDN Developer Lab](http://sdn-developer.elbrys.com) screen.
        1.  At this point Mininet runs, creates a virtual switch, connects it to your SDN Developer Lab and connects two virtual hosts (endpoints) to the virtual switch.  Leave this window open and running.
        1.  Return to [[Quick Start Guide|Quick-Start-Guide]]
        