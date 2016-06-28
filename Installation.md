#Installation guide
***
To install OaaS:

1. OpenNOP-SoloWAN must be installed in network node. Follow [[installation guide of SoloWAN's project|https://github.com/centeropenmiddleware/solowan/wiki/Installation%20SourceCode]]

2. Download code from git repository:

    `git clone https://github.com/carlosv5/OaaS-network`

3. Add OaaS service plugin in controller node (/etc/neutron/neutron.conf):

    `service_plugins = other_services,optimizer`

4. Install the optimizer files:

    `python script.py -n NODE -i [-r INSTALLPATH]`

5. Change Openstack files in order to add OaaS:

    `python script.py -n NODE`