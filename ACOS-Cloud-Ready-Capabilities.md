All ACOS platforms share the same software and configuration capabilities. This leads to a friction transition between form factors as needs change. No additional tooling is required for configuration task. This capabilities are backed by A10's Configuration Manager (CM) which is at the core of the ACOS control plane. We will cover specific features in this section that directly benefits integration into any cloud infrastructure. 

## AXAPI
The basis for all integration for supported automation frameworks such as OS is the API. The AXAPIv3.0 was designed with Hyper-media principals and a fully RESTful approach to API architecture. The AXAPI is backed by the ACOS CM which is the core of the A10 Policy Engine. Enables auto-generation of the axAPI and the cli. This also provides the necessary json output in order of A10 to auto generate the python SDK that is available on PyPi.

![](https://cloud.githubusercontent.com/assets/4080820/15558302/33a6378a-2296-11e6-88cc-f1f65c784312.png)

The aXAPI version 3.0 offers an HTTP interface that can be used to configure and monitor your ACOS device. The end-user can use the following HTTP methods to operate the AXAPI:

•	POST
•	GET
•	PUT
•	DELETE
Details about the usage of the above HTTP methods are covered in the Operations section.

In general, the API user will perform the following sequence of steps:

•	Log in: Request an authorization signature. See Logging On for details.
•	Use HTTP methods (POST, GET, etc), along with the authorization signature retrieved in Step 1, to configure or monitor the ACOS device. See Making an API call for details.
•	Log off: Inform the API that authorization is no longer needed for the signature retrieved in Step 1. See Logging Off for details.

To illustrate the RESTful aspects of the API below is a interaction with the API. 

Request:

    curl -k https://10.100.5.71/axapi/v3/auth \
    -H "Content-Type:application/json" \
    -d '{
        "credentials": {
        "username": "admin",
        "password": "a10"
        }
    }'


This example uses the default username (“admin”) and default password (“a10”) for the ACOS device.
If the credentials are valid, the API will return a JSON response like the one below:

Response:

    {
         "authresponse" : {
         "signature":"ea697a2bc0eb6ec9a1ec7723a3c9b0",
         "description":"the signature should be set in Authorization header for following request."
        }
    }

Virtual-Server Configuration Example:
For instance, in order to create an SLB virtual server, we would make the following POST request on the object’s URI /axapi/v3/slb/virtual-server :


    curl -k POST https://10.100.5.71/axapi/v3/slb/virtual-server \
        -H "Content-Type:application/json" \
        -H "Authorization: A10 ea697a2bc0eb6ec9a1ec7723a3c9b0" \
        -d '{
            "virtual-server": {
                "name": "a",
                "ip-address": "4.4.4.4",
                "enable-disable-action": "enable",
                "redistribution-flagged": 0,
                "arp-disable": 0,
                "policy": 0,
                "virtual-server": 0,
                "logging": 0,
                "stats-data-action": "stats-data-enable",
                "extended-stats": 0,
                "port-list": [
                        {
                                "port-number": 0,
                                "protocol": "tcp",
                                "range": 0,
                                "conn-limit": 8000000,
                                "reset": 0,
                                "no-logging": 0,
                                "use-alternate-port": 0,
                                "action": "enable",
                                "def-selection-if-pref-failed": "def-selection-if-pref-failed",
                                "ha-conn-mirror": 0,
                                "skip-rev-hash": 0,
                                "message-switching": 0,
                                "force-routing-mode": 0,
                                "reset-on-server-selection-fail": 0,
                                "clientip-sticky-nat": 0,
                                "extended-stats": 0,
                                "snat-on-vip": 0,
                                "stats-data-action": "stats-data-enable",
                                "syn-cookie": 0,
                                "no-auto-up-on-aflex": 0,
                                "no-dest-nat": 0,
                                "enable-scaleout": 0,
                                "auto": 0,
                                "ipinip": 0,
                                "use-rcv-hop-for-resp": 0,
                                "template-tcp": "default",
                                "template-virtual-port": "default",
                                "use-default-if-no-server": 0,
                                "a10-url": "https://100.31.1.101/axapi/v3/slb/virtual-server/a/port/0+tcp"
                              }
                           ]
                 }
           }'



These are the a building blocks for automation, a nice RESTful API. 

## Meta data and A10 Cloud-Services

Instance Metadata and User Data can be leveraged to complete configurations made available to systems through a metadata service. Instance Metadata and User data is available on an internal network segment (169.254.169.254) that is intercepted by the kernel space driver of some hypervisor in cloud infrastructures. This feature does three primary activities. The first to retrieve meta-data from the meta-data service, the second is to allow configuration through the user-data service and the third is to constrain through policy what can be utilized from the meta-data services. 

Note: By default this feature is disabled by default. You must template the image for this feature to work. It is planed for cloud ready images are made available as part of the natural release cycle. 

![](https://cloud.githubusercontent.com/assets/4080820/15558847/90a5f1f6-229a-11e6-81d2-8e4013f5103c.png)

There are security concerns associated with meta-data services. There is an assumption that all activity is within a trusted plain. Although this is convenient from a integration pattern it does pose substantial risk if meta-data can be altered while staged or while in flight. The next release will enable specific security capabilities that can be leveraged natively on ACOS to increase the level of security of this data. 

When the ACOS system initializes a check is done to determine if the system is a vThunder. If the system is a vThunder and the configuration is enabled for cloud services in the startup configuration. vThunder will consume the meta-data by making a call to the service. 

### ACOS Configuration:

    …
    !
    cloud-service meta-data
      enable
      provider openstack
    ! 
    …

Based on the provider configured the cloud_services module will call a provider configuration. The provider configuration describes what the meta_data end_points are. This is passed to the module get_meta_data() and based on all the configured endpoints the will populate the values in a referenced dictionary. 

### User-Data
When a user configures the user-data and passes it to the provider API during provisioning, the syntax and structure is YAML as specified by A10’s Cloud Services standard. The reason this was chosen is the ease of structure transformation to json. This will aid in expansion of services that can be configured and provide capabilities for application templates in the future. When the user-data is first retrieved the raw data of type string, if permitted by policy, is formatted and filled with the variables from the meta-data. If the key a10_blob is present this is a base64 encoded string. This string will be formatted separately if policy permits.   Below is the syntax definitions for the initial YAML structure:


    add_users:
        #this is the start of a user's configuration. All fields must be completed except ssh-key.
        - name: axapiuser
        passwd: 1234     #Password is required
        access_type: 7   #Access type. 0/7=>All, 1=>AXAPI, 2=>CLI, WEB=>4. Do a bitwise or to get any combination.
        privilage: 1     #Privilage. 0/nothing=> READ, 1=>WRITE, 2=>PART_EN_DIS, 3=>PART_READ,4=>PART_WRITE.
        ssh_key:  ssh-rsa AAAA...tlsDNi3 smoser@localhost #Add a users SSH Public Key. Example key is shortend.

    admin_chpasswd:  #Use this section to change the password of admin
        passwd: asdfg1234 #clear text password

    admin_ssh_key: ssh-rsa AAAA...tlssdi3 admin@localhost #Add a users SSH Public Key. Example key is shortend.

    # This is the start of the cloud services section if you want this to run on every boot this  
    #  must be configured in the user-data. Any configuration will be over written in the start-up
    #  config. add_user, admin_chpasswd and admin_ssh_keys are the only options not destructive to
    # the statup configuration.

    cloud-services:
        meta-data:
          #specifies that survice is permitted.
          action: enable
          #If a format key is present this will block meta-being utilized.
          no-user-data-autofill: 1
          #Prevents the admin password from being set.
          prevent-admin-passwd: 1
          #Prevents userdata from being set.
          prevent-user-add: 1
          #Specify the cloud provider. [AWS, AZURE, OpenStack] AWS and OpenStack is only supported at this time.
          provider: openstack
       
    a10_licensing:
        use_mgmt_port: True
        host:
            sfo.a10cloud.com
            iad.a10cloud.com
            pdx.a10cloud.com
        sn: 1234345
        interval: 3
        #meta data keys can be utilize to substitute configuration data. 
        instance_name: {instance-id}
        bandwidth_unrestricted: True
        connect: True

    a10_webserver:
        axapi-timeout-policy: 60
        axapi-session-limit: 100
        port: 8080
        secure-port: 8443
        secure-server: disable
        server: disable
    #This can be a configuration but is required to be in base 64.
    a10_blob:aW50ZXJmYgYWRkcmVzkyLjE2Ny4yLjM=

