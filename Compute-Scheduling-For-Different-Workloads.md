The service tenant concept can be built upon to create an even more flexible services offering. Application resources have different requirements to be serviced. Services that are leveraged may need to be more than just a vanilla service that assumes one size fits all. Examples of this are applications that may require hardware SSL Acceleration or acceleration. Additionally cases may include tiers of service which need to be able to leverage openstack for the automation capabilities but does not want all services to be comingled in the on the same compute resources for some reason. For example, the case where SR-IOV (single root input/output virtualization) is available only on specific compute nodes, you can extend a policy to permit utilization of 10% of resources for non SR-IOV guest.”

Taking this back to an A10 centric view for a moment, there are use cases where scheduling filters can be valuable for difference provider classes of A10 products. 


Examples of this are: 
    + vThunder scheduled on high performance hardware. 
    + vThunder scheduled on SR-IOV enabled hardware
    + vThunder schedule on SSL accelerated Hardware. 
    + vThunder scheduled due to proximity to service chain member. 
    + vThunder scheduled due to resource approximation. 
    + vThunder scheduled on dedicated compute. 
    + vThunder scheduled on Thunder HVA

All of these cases can be realized by providing meta-data to a specific service provider VM flavor and registering this filter.  The net results in an increase in sophistication in how services are deployed. 

For ADC functionality the need for high performance become critical when the policy depth of the ADC increases. Depending on oversubscription vCPU contention can arise. In order to address CPU oversubscription there may need to be a set of host that are dedicated for heavy network IO and specifically ADC performance needs. This can be addressed with the appropriate scheduling filters. 

## Scheduler Use Case Example: 

Next we will give a practical case of configuring a scheduler for allocating higher performance compute for and instance.  

The example objective is to create an aggregate that will schedule vThunder to be placed on higher performance compute nodes which have a 4x over subscription on CPU and memory.   As per the OpenStack Documentation: 

To configure the scheduler to support host aggregates, the scheduler_default_filters configuration option must contain the AggregateInstanceExtraSpecsFilter in addition to the other filters used by the scheduler. On the controller node edit the /etc/nova/nova.conf enable host aggregates filtering, as well as the other filters that are typically enabled:

	scheduler_default_filters=AggregateInstanceExtraSpecsFilter,RetryFilter,AvailabilityZoneFilter,RamFilter,ComputeFilter,ComputeCapabilitiesFilter,ImagePropertiesFilter,ServerGroupAntiAffinityFilter,ServerGroupAffinityFilter

For each compute node that will be dedicated there needs to be specific modifications to: the /etc/nova.conf. In our example set the CPU allocation key to 4. We will do the same thing for disk and memory. 

	cpu_allocation_ratio = 4.0
	ram_allocation_ratio = 1.5

	disk_allocation_ratio = 1.0

Now from the nova client issue the following command: 

	nova aggregate-create adc_compute nova

set the metadata that will be associated with the aggregate: 

	nova aggregate-set-metadata 1 vth=true

Add a Node to the group. 

	nova aggregate-add-host 1 high_performance_node1

	nova aggregate-add-host 1 high_performance_node2

Next we will need to create a flavor that will be utilized by for scheduling. In the example below we will create a vThunder flavor called vThunder.medium and set the RAM to 8192MB, disk to 12GB and vCPU to 2. 

	nova flavor-create vThunder.medium 1 8192 12 2

To tie all of this together add metadata that will be set on the flavor. 

        nova flavor-key vThunder.medium set aggregate_instance_extra_specs:vth=true

This meta data will signal to the scheduler that filters need to be applied. The compute nodes themselves have specific filters so the node does not become scheduled if it is an over subscribed state. Each of these nodes will be evaluated every time the flavor is called. 

Scheduling is core to being able to get Openstack and guest OS with performance needs to behave as expected. This topic also becomes important when leveraging platforms like Thunder HVA which we discuss in the next section. 

## Thunder HVA as a compute node

One use case that is a hybrid approach to cloud performance, involves Thunder HVA as a compute node. By adding the Thunder HVA as a compute node this can be assigned a host aggregate filter to the nova scheduler. The specific policy can then be leveraged for instantiating a vThunder on Thunder HVA verse a commodity compute node. This allows for a different class of service that can address performance issues that cannot directly benefit from horizontal scaling. A primary case is Packet and SSL offload. 

This case is a future use case however, we can easily see how the integration into openstack as a compute node is the next evolution of this product’s integration pattern. 

