<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Creating a Private Subnet

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-private)

**Author:** Łukasz Brodziak  
**Email:** lukasz.brodziak@gmail.com

---

## Creating a Private Subnet

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-private_afe1fdbd)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC or Virtual Private Cloud is a separate network inside lcoudenvironment. It is useful to make resources private but also helps to controlwhich resources are publicly available.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create a private subnet along with private route table and ACL.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is that you not only need a private route table to make the subnet private but also you need to create separate ACL denying all traffic.

### This project took me...

This project took me around an hour to create.

---

## Private vs Public Subnets

The difference between public and private subnets is that resources in the public subnet are publicly available on the internet. Private subnet resources keep resources private.

Having private subnets are useful because they help to protect sensitive resources like databases safe from unauthorised access.

My private and public subnets cannot have the same CIDR address range.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-private_afe1fdbd)

---

## A dedicated route table

By default, my private subnet is associated with my public route table, which makes this subnet a public one.

I had to set up a new route table because I need this subnet to be private and not exposed to the Internet traffic. This is achieved by creating a new, private, route table and associating it with my private subnet. 

My private subnet's dedicated route table only has one inbound and one outbound rule that allows only local connections between resources.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-private_b4b904b5)

---

## A new network ACL

By default, my private subnet is associated with the default ACL for my VPC.

I set up a dedicated network ACL for my private subnet because the default ACL allows all traffic to the subnet.

My new network ACL has two simple rules - deny all inbound and all outbound traffic of the subnet.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-private_1ed2cb07)

---

---
