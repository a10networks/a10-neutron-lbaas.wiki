
![](https://cloud.githubusercontent.com/assets/4080820/15558268/1dff8832-2296-11e6-8831-0ecaaca5b4c0.jpg)

> Note: These information contained on this wiki page is designed to provide the minimum information to deploy this driver.

   
To properly configure the driver, the administrator must decide on user vs service tenant architecture. If you are not familiar with the difference of Service Tenant Architecture place visit: [Service Tenant Architecture](https://github.com/a10networks/a10-openstack/wiki/User-or-Service-Tenant-Architecture)  

## Initial configuration steps for a service tenant.

You must have administrative access to Keystone. Currently A10's LBaaS Driver for scale out, supports only one service account. A10 recommends calling the service account a10service. 

Create the service account by issuing the following command:

> Step 1
       
    keystone tenant-create --name a10service --description "A10 Service Tenant"


> Note: Note the service tenant info (name, user, pass).

If the service is successfully created, you will get a similar response. 

    +-------------+----------------------------------+
    |   Property  |              Value               |
    +-------------+----------------------------------+
    | description |        A10 Service Tenant        |
    |   enabled   |               True               |
    |      id     | 6b69202e1bf234542345235423589122 |
    |     name    |            a10service            |
    +-------------+----------------------------------+

When a project is created you must add the service tenant to the project.  This can be accomplished by issuing the following command:

> Step 2

    keystone user-role-add --user=a10service --role=_member_ --tenant=mytenant


## Steps for both user and service tenant 


The user or service tenant needs to have the ability to create neutron ports. Identify the the networks you expect to instantiate the vThunders on.  Note the names of the networks and issue the following commands via the neutron client. 

> Step 3

    neutron port-create mgmt-net --fixed-ip ip_address=10.10.10.10

You should receive a response similar to the one below. 

    +----------------------+----------------------------------------------------------------------+
    | Field                | Value                                                                |
    +----------------------+----------------------------------------------------------------------+
    | admin_state_up       | True                                                                 |
    | binding:capabilities | {"port_filter": false}                                               |
    | binding:vif_type     | ovs                                                                  |
    | device_id            |                                                                      |
    | device_owner         |                                                                      |
    | fixed_ips            | {"subnet_id": "15a09f6c-87a5-4d14-b2cf-03d97cd4b456", "ip_address... |
    | id                   | f7a08fe4-e79e-4b67-bbb8-a5002455a493                                 |
    | mac_address          | fa:16:3e:97:e0:fc                                                    |
    | name                 |                                                                      |
    | network_id           | 2d627131-c841-4e3a-ace6-f2dd75773b6d                                 |
    | status               | DOWN                                                                 |
    | tenant_id            | 3671f46ec35e4bbca6ef92ab7975e463                                     |
    +----------------------+----------------------------------------------------------------------+


> Note: Make sure that the mgmt network can reach outbound to the internet, for utility licensing. If it does not please contact A10 support for access to the Local License Manager(LLM)_

> Note: Ensure Neutron Security Groups are configured such that traffic can leave and enter the network by specifying appropriately permissive ingress/egress rules.  Please see the Openstack documentation (http://docs.openstack.org/openstack-ops/content/security_groups.html) for further details.

## Create Flavor

> Step 4

You must create a flavor for vThunder host to utilize. 

**Minimums -**

    + 12GB root disk (not using a volume)
    + 4GB RAM
    + 1 CPU

To create with a minimum:

    nova flavor-create vThunder.small 1 4092 12 1


**Recommended -**

    + 12GB root disk 
    + 8GB RAM
    + 2 CPU

To create with recommended:

    nova flavor-create vThunder.medium 1 8192 12 2


## Load vThunder image into glance.

Download the image from: 

> Step 5

    https://www.dropbox.com/s/nb3q1aidwz2ill4/ACOS-4.0.3-GA.TrialUBM.qcow2?dl=0

Once the image is downloaded upload the image with the minimum requirements declared. 

> Step 6

    glance image-create --file ACOS-4.0.3-GA.TrialUBM.qcow2 --container-format bare --min-ram 4096 --disk-format qcow2 --min-disk 12 --name 'ACOS-4.0.3-GA.TrialUBM.qcow2'

> Step 7

## Test vThunder appliance for connectivity

Launch the vThunder from Horizon. Access the console and validate that the management interface has connectivity. This will be needed to access the A10 GLM or LLM.  Once connectivity is validated the instance can be terminated. 

> Step 8

## A10 LBaaS Software Installation

The A10 LBaaS Driver software must be installed on each neutron node. The packages are available on PyPi and github. You must have a github account to access private github content. 

One each neutron node run the following commands. 

> Step 9

    pip install a10-neutron-lbaas
    git clone https://github.com/a10networks/a10-openstack.git
    cd a10-openstack
    sudo -H pip install .
    a10-manage install

Once the installation has completed a directory and configuration file must be added on each node. To create the a10 driver config file on your neutron node issue the following commands: 

> Step 10

    mkdir /etc/a10
    cat > /etc/a10/config.py <<EOF

    import a10_openstack.lbaas.scaling.plumbing_hooks as hooks

    use_database = True
    keystone_auth_url = 'http://127.0.0.1:5000/v2.0'
    keystone_version = 2
    plumbing_hooks_class = hooks.ScalingGroupPerVIPPlumbingHooks

    devices = {}

    vthunder = {
        'api_version': '3.0',
        'username': 'admin',
        'password': 'a10',

        'nova_flavor': 'vthunder.small',
        'glance_image': 'ACOS 4.0.3',

        #'service_tenant': {
        #'tenant_name': 'demo',
        #'username': 'admin',
        #'password': 'admin'
        #}

       'vthunder_management_network': 'mgmt-net',
       'vthunder_data_networks': [ 'private' ],

      }

      EOF


#### Edit neutron.conf

Execute `a10-manage install` after installation.  It will list the necessary edits needed for neutron.conf if they have not been made already.

Enable the `A10Networks` provider in `neutron_lbaas.conf`. 

    service_provider = LOADBALANCERV2:A10Networks:neutron_lbaas.drivers.a10networks.driver_v2.ThunderDriver:default

> Step 11

Restart neutron on your neutron nodes.

     sudo service neutron-server restart

> Note: If the above command returns an error this means that service is not registered with System V init. Issue the following command to validate:  `service --status-all | grep neutron`. If the service is not registered please contact your OpenStack administrator on how to restart neutron. 

Install a10-neutronclient on administrators system. 

> Note: This system must support python version >=2.7.

A10 uses Neutron client extensions to provide CLI integration.  These can be installed with a single command:

> Step 12

    pip install a10-neutronclient

To validate the installation from the administrators command line interface (CLI) issue the following command:

> Step 13

    neutron help

If the installation is correct,  a series of commands prefixed by `a10-` will be displayed.  Client extensions can only be utilized with a Neutron server that has the A10 API extensions installed (see above).


#### Install the a10-horizon on all dashboard node(s).  

> Step 14

    pip install a10-horizon
    a10-horizon install 


If installed successfully, you should now have an A10 Networks panel under the Project navigation panel group on the left side.

## Create loadbalancer, check that it passes traffic.
    
> Step 15

    neutron lbaas-loadbalancer-create --name <lb name> <name or ID of LB subnet>
    neutron lbaas-listener-create --name <listener name> --loadbalancer <lbname> --protocol <TCP/HTTP/HTTPS/TERMINATED_HTTPS> --protocol-port <port number>
    neutron lbaas-pool-create --name <pool name> --lb-algorithm ROUND_ROBIN --listener <listener name> --protocol <TCP/HTTP/HTTPS>
    neutron lbaas-healthmonitor-create --delay 180 --max-retries 2 --timeout 30 --type TCP --pool <pool name>
    neutron lbaas-member-create --subnet <member subnet> --address <ip address> --protocol-port <port number> <pool name>


> Step 16

After the service has been created you can test the service from a system that has curl installed and has access to the network the listener resides on. If you have set everything up correctly, the `curl` command to the virtual-server should return the index page of your member server. This should be tested for HTTP and HTTP traffic. Curl will not work on arbitrary TCP services. If you are texting a non-HTTP service you can utilize telnet or you may need to test with the application. 

For HTTP: 

    curl http://lbaas-listener IP address>:<lbaas-listener port number>


For HTTPs:

   curl https://lbaas-listener IP address>:<lbaas-listener port number>


## Scale up

> Step 17

Find the scaling group created for your loadbalancer

    neutron a10-scaling-group-list

Add an additional worker to the scaling group. For convenience, scaling groups are named after the loadbalancer by default.

    neutron a10-scaling-group-worker-create <name or ID of scaling group>

You can list all the workers in scaling groups with

    neutron a10-scaling-group-worker-list

and scale down by deleting one

    neutron a10-scaling-group-worker-delete <ID of worker>

> Step 18

Repeat Step 16 for the listener of the scaling group after the scaling group is created. 