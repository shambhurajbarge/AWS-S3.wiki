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
* Network: first three represent network
* host: last one represent host

# Subnet:
- logically partition of VPC within AZ.
- 1 AZ can have multiple subnet.
- 1 subnet can not span across AZ.
- Public Subnet -An internet Access.
- Private Subnet - no internet Access.
- Ip assigned to one subnet should not overlap with another subnet called CIDR Overlapping issue. use tool to assign IP address.
https://mxtoolbox.com/subnetcalculator.aspx
- **Every Subnet has 5 IP reserved by default. remained used for deployed application** eg- 256 Ips in one subnet then 251 IPs can be used 5 are reserved.

* Route Table:
 * VPC Come up with default main route table
 *
*


