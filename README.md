# Azure VM with Network Security Group (NSG)

## Overview

This project demonstrates how to secure an Azure Virtual Machine using a Network Security Group (NSG). An NSG is a set of allow and deny rules that filters inbound and outbound network traffic. Here, an NSG allows only SSH access to a public VM, while a private VM stays unreachable from the internet.

## Objective

- Create a Resource Group and a Virtual Network with public and private subnets
- Create an NSG and add an inbound rule to allow SSH (port 22)
- Associate the NSG with the public subnet
- Deploy a public VM and a private VM, then verify connectivity

## Architecture / Workflow

```
Internet → NSG (Allow SSH 22) → Public Subnet (vm1) → Private Subnet (vm2)
```

## Prerequisites

- An active Microsoft Azure subscription
- An SSH client (CMD, PowerShell, or Linux terminal)
- Basic knowledge of Linux and networking
