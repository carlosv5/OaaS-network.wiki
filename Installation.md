#Installation guide
***
To install OaaS:


1. Install git

    `apt-get update`

    `apt-get install git`

2. OpenNOP-SoloWAN must be installed in network node. Follow [[installation guide of SoloWAN's project|https://github.com/centeropenmiddleware/solowan/wiki/Installation%20SourceCode]]

3. Download code from git repository:

    `git clone https://github.com/carlosv5/OaaS-network /tmp/OaaS-network`

4. Add OaaS service plugin in controller node (/etc/neutron/neutron.conf):

    `service_plugins = other_services, optimizer`

5. Check in Horizon that exists the tab _optimizer_

6. Install the optimizer files:

    `python oaas.py -n NODE -i [-r INSTALLPATH]`

7. Change Openstack files in order to add OaaS:

    `python oaas.py -n NODE`

8. If optimizer does not get the state active, restart neutron-l3-agent in network node and delete this optimizer

    `service neutron-l3-agent restart`