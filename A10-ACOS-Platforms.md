A10 Networks has three platforms that can achieve integration with OpenStack, Thunder, Thunder-HVA and vThunder. The Thunder and Thunder-HVA are both Hardware platforms that provide their own unique capabilities that can address specific use cases. These hardware platforms generally provide high throughput for network traffic and SSL key exchange, as well as SSL bulk crypto operations. Thunder hardware was the basis for the original LBaaSv1 driver and has been fully tested in the OS Neutron environment (Neutron is the name of the project that addresses networking automation within OS). vThunder is a virtual appliance that can leverage the cloud compute infrastructure that most organizations are implementing. 


## Thunder
The A10 Thunder Series Appliances are a family of hardware and software solutions ready to match a wide variety of deployment needs whether it be on premise or in the cloud. Powered by ACOS, these products bring a unique combination of shared memory architecture, 64-bit scalability and advanced flow processing delivering unparalleled price-performance.

Our Thunder Series line of hardware appliances fits a wide variety of networks with entry level models starting at 5 Gbps and moving up to 220 Gbps high-performance appliance for your most demanding requirements.

## vThunder 
The virtualized version of the Thunder Series appliances, vThunder runs atop your choice of industry leading hypervisor for maximum flexibility. vThunder virtual appliances are available for both Thunder ADC line of Application Delivery Controllers (Thunder ADC) and Thunder CGN line of Carrier Grade Networking gateways (Thunder CGN) product lines. With vThunder virtual appliances, you gain a flexible and easy-to-deploy appliance featuring advanced services for any enterprises, web giant, or service provider, on demand.

The vThunder ADC provides advanced L4-L7 ADC services (including security) and server load balancing. The vThunder CGN provides IPv4 scaling with Carrier Grade NAT (CGNAT) and IPv6 migration capabilities. Additionally, as part of our aCloud Services Architecture, vThunder is a key enabler for Cloud IaaS data centers.

For predictable performance, our hybrid virtual appliances (THUNDER HVA) also run your choice of vThunder virtual instances. vThunder provides the same feature set and Advanced Core Operating System (ACOS) as Thunder Series hardware appliances, enabling the same operational experience.


vThunder Virtual Appliances	
   + vThunder ADC
   + vThunder CGN
Other vThunder Products	
   + vThunder HVA
   + vThunder for AWS
   + vThunder for Microsoft Azure
   + vThunder Pay-as-you-Go (for Cloud IaaS data centers)
   + Supported Hypervisors	

VMware ESXi 4.0 or higher
   +  KVM
   + Citrix XenServer 6.0 or higher (ADC only)
   + Microsoft Hyper-V (ADC only)

Licenses	
   +  Lab/Developer Edition Production-
   +  Entry Level/Lab Editions: 200 Mbps and 1 Gbps
   + Production – High-performance
   + Editions: 4 Gbps and 8 Gbps
   + GLM Licensing. 

## Thunder HVA

Thunder HVA hybrid virtual appliances deliver hardware acceleration and hypervisor-based strong isolation supporting high-performance multi-tenancy and service chaining. The Thunder HVA family offers multiple independent virtualized application delivery controller (ADC) and virtualized carrier grade networking (CGN) functionality on a single hardware device resulting in lower CAPEX and OPEX for new or existing ADC, server load balancing, security, IPv4 scaling and IPv6 migration projects.

With Thunder HVA appliances, IaaS Cloud operators can enable their tenants to spawn new instances on demand, and support dynamic L4-L7 service insertion according to tenant-defined or provider-defined policies.

Thunder HVA hardware virtualization appliances support multi-tenancy and multiple vThunder instances with strong tenant isolation, data separation and individual policy management. Thunder HVA is designed to simplify data center architecture and operations by offering high-performance hardware and software in a compact form factor optimized for data center deployments.

## Hypervisor-Support

While OpenStack can manage a variety of hypervisors, for the remainder of this document we will focus on KVM as the hypervisor of choice. 

vThunder supports the following hypervisors:
   + VMware ESXi 4.0 or higher
   + KVM
   + Citrix XenServer 6.0 or higher (ADC only)
   + Microsoft Hyper-V (ADC only)

