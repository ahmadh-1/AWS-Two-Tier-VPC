# AWS Two-Tier VPC with Bastion Host & NAT Gateway

## Project Summary

I designed and deployed a two-tier network on AWS that separates public-facing resources from private workloads. The VPC has a public subnet and a private subnet. The private subnet has outbound-only internet access through a NAT Gateway, and I reach it over SSH through a bastion host in the public subnet. Security groups control who can connect to each tier.

![Architecture diagram](diagrams/two-tier-vpc-architecture.svg)

## Architecture at a Glance

| Component           | Configuration                                               |
| ------------------- | ----------------------------------------------------------- |
| VPC                 | `10.0.0.0/16` in `eu-west-2` (London)                       |
| Public subnet       | `10.0.1.0/24` in `eu-west-2a`                               |
| Private subnet      | `10.0.3.0/24` in `eu-west-2a`                               |
| Internet Gateway    | Attached to the VPC                                         |
| NAT Gateway         | In the public subnet, backed by an Elastic IP               |
| Public route table  | `10.0.0.0/16` → local, `0.0.0.0/0` → Internet Gateway       |
| Private route table | `10.0.0.0/16` → local, `0.0.0.0/0` → NAT Gateway            |
| Bastion host        | Ubuntu EC2 in the public subnet, with a public IPv4 address |
| Private instance    | Ubuntu EC2 in the private subnet, with no public IP         |

The resource map below shows how the pieces connect.

![VPC resource map](screenshots/02-resource-map.png)

## What I Built

### Network

<<<<<<< HEAD

- I created a VPC (`10.0.0.0/16`) and split it into a public subnet (`10.0.1.0/24`) and a private subnet (`10.0.3.0/24`).
- I attached an Internet Gateway to give the public subnet inbound and outbound internet access.
- I deployed a NAT Gateway, backed by an Elastic IP, in the public subnet so the private subnet has outbound-only internet access.

<details>
<summary>Screenshots: VPC, subnets and Internet Gateway</summary>

![VPC details](screenshots/01-vpc-details.png)

![Public subnet details](screenshots/03-public-subnet.png)

![Private subnet details](screenshots/04-private-subnet.png)

![Internet Gateway details](screenshots/05-internet-gateway.png)

</details>

<!-- TODO: add screenshots/11-nat-gateway.png (NAT gateway details page showing the Elastic IP and the public subnet) -->

![NAT Gateway details](screenshots/11-nat-gateway.png)

### Routing

- **Public route table:** I routed `0.0.0.0/0` to the Internet Gateway, so my public EC2 can send and receive internet traffic.
- **Private route table:** I routed `0.0.0.0/0` to the NAT Gateway, so my private EC2 can reach the internet without being reachable from it.
- **Local route:** I kept the default `10.0.0.0/16` route in both tables, so the public EC2 can reach the private one over SSH.

![Public route table routes](screenshots/06-public-route-table-routes.png)

![Private route table routes](screenshots/08-private-route-table-routes.png)

<details>
<summary>Screenshots: route table subnet associations</summary>

![Public route table association](screenshots/07-public-route-table-association.png)

![Private route table details](screenshots/09-private-route-table-details.png)

# </details>

- I created a VPC (10.0.0.0/16) and split it into a public subnet and a private subnet.
- I attached an Internet Gateway to give the public subnet inbound and outbound internet access.
- I deployed a NAT Gateway, backed by an Elastic IP, in the public subnet so the private subnet has outbound-only internet access.

### Routing

- Public route table: I routed 0.0.0.0/0 to the Internet Gateway, so my public EC2 can send and receive internet traffic.
- Private route table: I routed 0.0.0.0/0 to the NAT Gateway, so my private EC2 can reach the internet without being reachable from it.
- Local route: I kept the default 10.0.0.0/16 route in both, so my public EC2 can reach the private one over SSH.
  > > > > > > > fae5b2d3deac2840c9a4849399c9913fcd7daf7b

### Compute

- I launched a public EC2 instance with a public IPv4 address, which I also used as the bastion host.
  <<<<<<< HEAD
- # I launched a private EC2 instance with no public IP, so it is only reachable from inside the VPC.
- I launched a private EC2 instance with no public IP, so it's reachable only from inside the VPC.
  > > > > > > > fae5b2d3deac2840c9a4849399c9913fcd7daf7b

### Security Controls

<<<<<<< HEAD

- # I restricted the public EC2's security group to allow SSH and HTTP only from my own public IP (`/32`).
- I restricted the public EC2's security group to allow SSH and HTTP only from my own public IP (/32).
  > > > > > > > fae5b2d3deac2840c9a4849399c9913fcd7daf7b
- I restricted the private EC2's security group to allow SSH only from the public EC2's security group, using a security group reference instead of a CIDR range.
- I gave each instance its own key pair and used SSH agent forwarding, so no private key is stored on the internet-facing instance.

<!-- TODO: add screenshots/10-security-groups.png (inbound rules for both security groups, with your IP blurred) -->

<<<<<<< HEAD
![Security group inbound rules](screenshots/10-security-groups.png)

## Validation

**1. Bastion access and outbound internet from the public subnet.** I connected from my laptop to the bastion over SSH, then pinged `google.com` to confirm the public subnet reaches the internet through the Internet Gateway.

![SSH to the bastion host](screenshots/12-ssh-bastion.png)

**2. Private instance access through the bastion.** From the bastion I connected to the private instance (`10.0.3.31`) using agent forwarding. The private instance can also ping `google.com`, so its outbound traffic is working through the NAT Gateway.

![SSH hop from the bastion to the private instance](screenshots/13-ssh-hop-private.png)

**3. The private instance egresses through the NAT Gateway.** Running `curl ifconfig.me` on the private instance returns the NAT Gateway's Elastic IP (`51.24.29.222`), not an address of the instance itself.

![curl ifconfig.me from the private instance](screenshots/14-nat-test.png)

```bash
# Laptop -> bastion
ssh -i "<key>.pem" ubuntu@<bastion-public-ip>

# Bastion -> private instance (agent forwarding, so no key is stored on the bastion)
ssh ubuntu@10.0.3.31

# On the private instance: confirm outbound access goes through the NAT Gateway
curl ifconfig.me
ping -c 3 google.com
```

## Lessons Learned

- **Stopping and starting the bastion changes its public IP.** I had to update my SSH command after a restart. Attaching an Elastic IP to the bastion would keep the address stable.
- **`Permission denied (publickey)` is not a network error.** It means the connection reached the SSH server and the key or username was rejected. A blocked security group shows up as a timeout instead.
- **Security group references beat CIDR rules for the private tier.** The private instance allows SSH from the bastion's security group, so the rule keeps working even if the bastion's IP changes.

## Cost & Teardown

NAT Gateways and public IPv4 addresses are billed by the hour, so delete the project when you are done. Tear it down in this order:

1. Terminate both EC2 instances.
2. Delete the NAT Gateway and wait for it to reach the `Deleted` state.
3. Release the Elastic IP.
4. Detach and delete the Internet Gateway.
5. Delete the subnets and the custom route tables.
6. Delete the VPC.

## Next Steps

- Add a second Availability Zone with another private subnet and NAT Gateway for high availability. Both subnets are currently in `eu-west-2a`.
- Attach an Elastic IP to the bastion host.
- Replace the bastion with AWS Systems Manager Session Manager, so no inbound SSH is needed.
- Rebuild the project in Terraform.
- # Add an Application Load Balancer in the public tier in front of an app running in the private tier.
- I confirmed bastion access by connecting from the public instance to the private instance over SSH.
- I confirmed outbound access through the NAT Gateway by sending an HTTPS request (ping google.com) from the private instance.
  > > > > > > > fae5b2d3deac2840c9a4849399c9913fcd7daf7b
