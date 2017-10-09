In 2013 A10, Intel and others tried to get a Services VM Framework in place for the openstack community. At the time HA Proxy was the reference architecture for LBaaS and the LBaaS community did not want to address orchestration of LBaaS Services. Though our ideas were not adopted at the time we at least were able to expose the community to various topics. In this section we will outline and discuss various concepts around virtualization.

To start lets first explore specific concepts to virtualization of appliances. This specifically has to do with the way that a platform can be virtualized. These are important concepts in order to facilitate the automation and placement policies that determine the over system health, security and manageability. 

The following terms are derived from the advanced service VM framework white paper that was publish and made a blue print in 2013. Many of these terms and types of virtualization are actually root in 1970’s era computer science books and have been implemented as early as the late 70. However, these models still exist today because of the fundamentals of computing have not changed since the invention of the microprocessor. 

## Terms:

### Service VM:

Is a type of Virtual Machine that provides specialized functions to be offered and consumed as services. A Service VM is a provider for singleton services, logical services or virtual appliances and services.  A Service VM provides management connectivity for instantiation of services.

![](https://cloud.githubusercontent.com/assets/4080820/15558278/1e192044-2296-11e6-86a1-b6eba8eb3ede.png)

### Singleton Service 

Inherited type for a Service VM and provides a one-to-one mapping to a service VM and the service. The service VM forfeits that ability to service other request if allocated by a Singleton Service Instance.

![](https://cloud.githubusercontent.com/assets/4080820/15558279/1e1b4b76-2296-11e6-9247-3af6fb7032ef.png)

## Virtual Appliance

Logical configuration container or security container, which resides on a Service VM. A virtual appliance can support a virtual service or logical services. Virtual Appliances should not be nested within another Virtual Appliance. Multiple virtual appliances can reside on Service VM. A Virtual Appliance can be mapped to a single virtual service instance, tenant or may contained single or mixed tenant logical services instances.  Virtual Appliances should be treated as an independent devices what have a dependence on the parent Service VM. 

Utilizing A10 terms this is a Application Delivery Partition or L3V partition. 

1[](https://cloud.githubusercontent.com/assets/4080820/15558282/1e2c8f58-2296-11e6-8e9a-235e8673a1d7.png)

The Service VM and the logical Singleton service are the same concepts. Except the Service VM are the base line building blocks of all other virtualization concepts. Each of these concepts can be group by deciding if the Service VM will be shared between services or they will be dedicated.

## Service VM Use Cases

The following describe what are expected to be the most common use cases for Service VMs. In all of the cases there could be 1-1, 1-n or n-1 mapping of interface to LSI,VSI, SSI, Service VMs or Virtual Appliances.

### Use case 1: 
Single Tenant Singleton Service Instance (SSI)
    + Default case
    + Tenant creates a Service Object Request with Instance_TYPE is SSI
    + Service VM is created/scheduled that is owned by the tenant
    + Service VM hosts one Service Instance
    + Data Ports can only plug into network(s) owned by tenant
    + Tenant can choose to set credentials for direct access
 
![](https://cloud.githubusercontent.com/assets/4080820/15558280/1e26bb96-2296-11e6-82e4-96b258e96baf.png)


### Use case 2: 

Single Tenant, Multiple Logical Service Instances on a Service_VM (LSI on Service_VM)
    + Tenant has CRUD but can not set administrative direct access
    + Instance_Type == LSI and multi-tenant == false
    + Service VM hosts multiple Logical Service Instances
    + Each logical service instance is scheduled/pinned to a tenant
    + Data ports of each Logical Service Instances can be shared with other logical services places on the same Service_VM and can only be plug into only owner tenants network(s).
    + Source Network Address Translation may occur.

![](https://cloud.githubusercontent.com/assets/4080820/15558269/1e0143ac-2296-11e6-93a6-b8fb378c66ac.png)

### Use case 3: 

Multiple Tenants with Logical Service Instances on a Service_VM (MT_LSI on Service_VM).
    + Tenant has CRUD but can not set administrative direct access
    + Instance_Type == LSI and multi-tenant == True 
    + Each logical service instance is scheduled/pinned to a tenant but Service_VM not owned by tenant.
    + Data ports of each Logical Service Instances can be shared with other logical services places on the same Service_VM and can only be plug into owner of Service_VM tenants network(s). LSI can also have dedicated ports.
    + Source Network Address Translation may occur.

![](https://cloud.githubusercontent.com/assets/4080820/15558271/1e024374-2296-11e6-95bb-37a229db2935.png)


### Use case 4: 
Single Tenant Service_VM, Multiple Logical Service Instances on a Virtual Appliance.
    + Tenant has CRUD on LSI but can not set administrative direct access
    + Tenant has direct access to Virtual Appliance.
    + Tenant has direct access to Service VM
    + Instance_Type = LSI and multi-tenant = false and use_va = true
    + Service VM hosts multiple virtual appliances and under tenant control.
    + Each virtual appliance and its LSI is scheduled/pinned to a tenant
    + Data ports of each Logical Service Instances can be shared with other logical services in the same Virtual Appliance.
    + Source Network Address Translation may occur.

![](https://cloud.githubusercontent.com/assets/4080820/15558274/1e13491c-2296-11e6-9ac9-8def5d71794c.png)


### Use case 5: 
Multi-Tenant, Multiple Logical Service Instances on a Virtual Appliance
     +Tenant has CRUD but can not set administrative direct access
     +Tenant has no direct access to Virtual Appliance.
     +Tenant has no direct access to Service VM
     +Instance_Type = LSI and multi-tenant =True and use_va = true
     +LSI is scheduled/pinned to a tenant however there is a delegation of access control to the Service_VM owner
     +Data ports of each Logical Service Instances can be shared with other logical services in the same Virtual Appliance.
     + Source Network Address Translation may occur.

![](https://cloud.githubusercontent.com/assets/4080820/15558272/1e035ff2-2296-11e6-9749-2a01d5633242.png)

Use case 6:  Virtual Service Instance on Tenant Owned Service VM
    + Tenant has CRUD to VSI
    + Tenant has access to Virtual Appliance.
    + Tenant has direct access to Service VM
    + Instance_Type = VSI and multi-tenant = false
    + VSI is scheduled/pinned to a tenant
    + Data ports of the VSI may not share.
    + Source Network Address Translation may occur.

![](https://cloud.githubusercontent.com/assets/4080820/15558277/1e1740f8-2296-11e6-9e88-17064d0f6c20.png)

### Use case 7:  
Virtual Service Instance on Multi-Tenant Service VM
    + Tenant has CRUD to VSI
    + Tenant has access to Virtual Appliance.
    + Tenant has no direct access to Service VM
    + Instance_Type = VSI and multi-tenant = true
    + VSI is scheduled/pinned to a tenant
    + Data ports of the VSI may not share.
    + Source Network Address Translation may occur.

![](https://cloud.githubusercontent.com/assets/4080820/15558276/1e173658-2296-11e6-9166-ac93c4326c56.png)
