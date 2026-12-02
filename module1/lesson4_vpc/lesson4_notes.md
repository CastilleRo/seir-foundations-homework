# Lesson 4 Notes

## How I put each EC2 in a different public subnet

I chose the VPC and subnet in the launch wizard under Network settings (Edit). I picked `balerica-vpc` as the VPC, then a different subnet for each instance: `balerica-public-a` for balerica-web-a, `balerica-public-b` for balerica-web-b, and `balerica-public-c` for balerica-web-c. I made sure each instance got a public IPv4 address by setting Auto-assign public IP to Enable in the Network settings of each launch. Before the port 80 page would load, I had to turn on DNS hostnames for the VPC, attach an Internet Gateway, create a public route table with 0.0.0.0/0 pointing to the IGW and associate it with all three public subnets, and create a security group in my VPC that allows HTTP (port 80) from My IP. Two things went wrong. First, the wizard defaulted the subnet to public-b when I wanted public-a, so I changed it before launching. Second, my first security group had no inbound rule, so I added HTTP from My IP before launching any instance. My first screenshot of instance B also used the raw IP address instead of the Public IPv4 DNS name, so I retook it with the DNS name in the address bar.

## Cleanup

I terminated all three instances, confirmed EC2 Volumes and Elastic IPs were empty, and deleted `balerica-vpc` (`vpc-02b9fe7710efc9bd3`). AWS deleted the VPC and 6 other resources (subnets, route table and IGW).
