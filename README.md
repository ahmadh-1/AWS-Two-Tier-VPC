# AWS-Two-Tier-VPC with Bastion Host & NAT Gateway

## Project Summary

I designed and deployed a two-tier network on AWS that seperates public facing resources from private workloads. I built a public VPC with both private and public subnets, and only allowing the private subnet outbound only internet access through a NAT Gateway. Access has been secured with security groups and a bastion host.

(insert image here)

## What I built

### Network

- I created a VPC (10.0.0.0/16) and split it into a public subnet and a private subnet.
- I attached an Internet Gateway to give the public subnet inbound and outbound internet access.
- I deployed a NAT Gateway, backed by an Elastic IP, in the public subnet so the private subnet has outbound-only internet access.


### Routing

- Public route table: I routed 0.0.0.0/0 to the Internet Gateway, so my public EC2 can send and receive internet traffic.
- Private route table: I routed 0.0.0.0/0 to the NAT Gateway, so my private EC2 can reach the internet without being reachable from it.
- Local route: I kept the default 10.0.0.0/16 route in both, so my public EC2 can reach the private one over SSH.

### Compute

- I launched a public EC2 instance with a public IPv4 address, which I also used as the bastion host.
- I launched a private EC2 instance with no public IP, so it's reachable only from inside the VPC.

### Security controls

- I restricted the public EC2's security group to allow SSH and HTTP only from my own public IP (/32).
- I restricted the private EC2's security group to allow SSH only from the public EC2's security group, using a security group reference instead of a CIDR range.
- I gave each instance its own key pair and used SSH agent forwarding, so no private key is stored on the internet-facing instance.

### Validation

- I confirmed bastion access by connecting from the public instance to the private instance over SSH.
- I confirmed outbound access through the NAT Gateway by sending an HTTPS request (ping google.com) from the private instance.
