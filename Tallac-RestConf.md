
### Connect SDN Developer Lab Controller as the OpenFlow controller for Tallac AP.
1. In [Tallac's cloud management GUI](https://cloud.tallac.com) select the Site that you want to connect.
1. In the [Tallac's cloud management GUI](https://cloud.tallac.com) on the left side, select 'Configuration', then select 'OpenFlow Settings', then select 'Edit'.
    1. In the 'OpenFlow Settings' configure the following information to connect it with SDN Developer Portal:
         1. OpenFlow Controller:  <IP address of your SDN Developer Portal Controller>  Check the header of the SDN Controller table in [SDN Developer Lab](https://sdn-developer.elbrys.com)
         1. Port:  <OpenFlow port of your SDN Developer Portal>  Check the header of the SDN Controller table in [SDN Developer Lab](https://sdn-developer.elbrys.com)
         1. Use a Secure Connection:  *DISABLE* (uncheck)
    1. Select 'Save'.
1. The Tallac AP is now configured to use your SDN Developer Lab's OpenFlow controller.