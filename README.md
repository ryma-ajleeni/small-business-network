# Enterprise Small Business Network Design & Implementation

## Project Overview

This project focuses on designing and implementing a small business network using Cisco Packet Tracer.

The network is designed for a company with three departments: Administration, IT Department, and Customer Service.

Each department operates on a separate VLAN to improve network organization, security, and management.

## Project Objectives

- Design a structured small business network.
- Configure VLANs for department segmentation.
- Implement Inter-VLAN Routing using Router-on-a-Stick.
- Configure IPv4 addressing and subnetting.
- Implement DHCP for automatic IP assignment.
- Configure DNS and HTTP services.
- Test network connectivity.
- Perform network troubleshooting.

## Network Devices

- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 6 PCs
- 1 Server

## VLAN & IP Addressing Plan

| Department | VLAN | Network | Default Gateway |
|---|---|---|---|
| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT Department | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Customer Service | 30 | 192.168.30.0/24 | 192.168.30.1 |

## Server Configuration

- IP Address: 192.168.20.10
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.20.1
- DNS Server: 192.168.20.10

## Technologies & Protocols

- Cisco Packet Tracer
- Cisco IOS
- VLANs
- IEEE 802.1Q
- Router-on-a-Stick
- IPv4
- DHCP
- DNS
- HTTP
- TCP/IP

## Network Testing

- Ping connectivity tests.
- Inter-VLAN communication.
- DHCP verification.
- DNS resolution.
- HTTP server access.
- Network troubleshooting.

## Author

Ryma Ajleeni

GitHub: https://github.com/ryma-ajleeni
