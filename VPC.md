# VPC [Virtual Private Network]
- Logically isolated network in the cloud
- Regional Service
- Aws Every Region has Default VPC.
* Things needed to setup VPC:
 * Region
 * Range of IP Addressess - Ip adddress is a number to Indentify electronic Device Over network.
 * CIDR - Classless Inter Domain routing - helps to defne range of IP.

# CIDR
 * IPv4 - 32 bit representation of IP address: 
- traditional method: Devide IP adrress into 5 class: Cons- wastage of IP addressess

![image](https://github.com/shambhurajbarge/AWS-S3/assets/46330533/ccc39030-2dcb-405e-942a-9c16cdc55945)
- Todays Method:
![image](https://github.com/shambhurajbarge/AWS-S3/assets/46330533/21ab8683-69ab-412f-a47b-77fbacb792ba)

- CIDR Ip Count Formula:
![image](https://github.com/shambhurajbarge/AWS-S3/assets/46330533/cc82468f-6184-4509-a8e9-403af1e5f145)

* 1 bits = 0 or 1 represent with 0 or 1.
* 1 Byte == 8 Bits == 11111111 = 00000000 = 10010111  == 0-255 positive number
* Ip address: 1 byte.1 byte.1 byte.1 byte == 32 bits == 4 bytes
* Min IP: 0.0.0.0 Max: 255.255.255.255
* Network address: first three represent network, fixed
* host address: last one represent host, variable
![image](https://github.com/shambhurajbarge/AWS-S3/assets/46330533/90e62eea-9280-4e72-bdbb-04a31871df69)

# Subnet:
- logically partition of VPC within AZ.
- 1 AZ can have multiple subnet.
- 1 subnet can not span across AZ.
- Public Subnet -An internet Access.
- Private Subnet - no internet Access.
- Ip assigned to one subnet should not overlap with another subnet called CIDR Overlapping issue. use tool to assign IP address.
https://mxtoolbox.com/subnetcalculator.aspx

# Reserved IP Address:
- **Every Subnet has 5 IP reserved by default. remained used for deployed application** eg- 256 Ips in one subnet then 251 IPs can be used 5 are reserved.
<img width="284" alt="image" src="https://github.com/shambhurajbarge/AWS-S3/assets/46330533/71d76947-95b3-43d2-848a-a5cf412b5270">


-In each subnet CIDR block, the first 4 IP addresses and the last IP address are not available to users and cannot be assigned to instances. For example, in the subnet of the 10.0.0.0/24 CIDR block, the following 5 IP addresses are reserved.
VPC - 10.0.0.0/16
Subnet-1: 10.0.0.0/32
Subnet-2: 10.0.0.1/32

* Route Table:
 * VPC Come up with default main route table
 * Destination: Final Place, where you want to Go.
 * Target: Medium Through Which you want to travel
 * eg: Suppose You want to go Mumbai to Delhi Via Flight: here Destination is Delhi and target is Flight.
 * eg2: Want to connect IG to One Subnet: Select one IP Address as destionation like 0.0.0.0 as Destination IP and Internet GW is Medium.


* Steps to create Public And Private Subnet and launch ec2 instance in public GW.
1. Create VPC
2. Create 2 subnets
3. Create Internet Gateway.
4. Attach IG to Created VPC.
5. Create Route Table.
6. Route Table: Edit and add IG.
7. Change Route table Association in VPC with Subnet.


* Internet GW:

* Nat GW:
-A Network Address Translation (NAT) gateway is a service that allows private subnet instances to connect to services outside of a virtual private cloud (VPC) while preventing external services from connecting to the instances
- Deployed in Public Subnet.
- Able to communicate with Internet GW.
- Allow: out-bound Traffic , Restrict- in-bound traffic
- NAT GW has Elastic IP Address, Static IP Address.- Supose one ec2 failed then same elastic Ip can be use for new Ec2, Improve User experience.
- Nat GW attached to Public subnet.
- Route table of private subnet update with Nat GW 0.0.0.0/0 (anywhere)
-

![image](https://github.com/shambhurajbarge/AWS-S3/assets/46330533/ac52356a-5f2b-44ed-9b3f-e0f383ab8671)

* Connect private Ec2 instanace from public ec2:
 * SSH Client/Cmd with pem keys.

* VPC EndPoint:
 * Connect Private Subnet resources to other Aws resources (S3, Lambda) with out using internet (As Nat GW uses internet for connection).
 * Most Secured way
 * 




