This page walks you through running your first RESTCONF application.

1.  Be sure you have done all the steps in [[Quick-Start-Guide|Quick-Start-Guide]] before this step.
1.  Open a terminal window
1.  In the terminal window:
    1.  Copy the FirstSdnApp sample applications to your computer
  
    ```bash
    git clone https://github.com/Elbrys/FirstSdnApp.git
    ```
    1.  Change directory into the FirstSdnApp sample applications

    ```bash
    cd FirstSdnApp
    ```
    1.  Run the FirstRestconfApp application, providing it a set of flags.

    ```bash
    python FirstRestconfApp.py --id <ID> --secret <SECRET> --server <IP> --port <RPORT>
    ```

* Where:
     * _**ID**_:  Currently this is always: admin   For OpenNAC apps and a future version of the Lab it will be the SDN App Id found in the header of the 'SDN Applications' table on the [SDN Developer Lab](http://sdn-developer.elbrys.com) screen.
     * _**SECRET**_:  Currently this is always: admin   For OpenNAC apps and a future version of the Lab it will be the SDN App Secret found in the header of the 'SDN Applications' table on the [SDN Developer Lab](http://sdn-developer.elbrys.com) screen.  You will need to click the 'eyeball' icon to reveal the secret.
     * _**IP**_:  IP Address of controller found in the 'SDN Controller' table on the [SDN Developer Lab](http://sdn-developer.elbrys.com) screen.
     * **_RPORT_**:  TCP port number of the RESTCONF API of the controller found in the 'SDN Controller' table on the [SDN Developer Lab](http://sdn-developer.elbrys.com) screen.
1.  Congratulations!  You just ran your first SDN Application using the Elbrys SDN Developer Lab.
1.  Go back to the [[Wiki Home|Home]] for ideas on what to do next.