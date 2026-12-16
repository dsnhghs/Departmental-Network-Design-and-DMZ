Departmental Network Design and DMZ | Cisco Packet Tracer
Author: Sean Hughes  
Coursework: Information Technology, University of Cincinnati  
Platform: Cisco Packet Tracer  
Focus: Network segmentation, IPv4 addressing, gateways, basic device configuration, and connectivity testing
Project Overview
This project explores designing a Packet Tracer network for multiple organizational departments, with a separate demilitarized zone (DMZ). The network design includes Executive Staff, Finance & Accounting, Manufacturing, Sales, and a DMZ. The aim is to organize devices into clearly labeled networks and evaluate whether hosts can reach the intended gateways and destinations.
This README documents the assignment requirements and the steps I worked through. Final addressing details and successful test outcomes still need to be verified against the original `.pkt` file and screenshots.
Project Objectives
Represent each department and the DMZ in the network topology.
Plan and document IP addressing, subnet masks, and default gateways.
Label devices with IP addresses and subnets with network addresses and CIDR notation.
Practice entering configuration commands on network devices.
Test required paths using Packet Tracer's ping functionality.
Troubleshoot configuration and connectivity issues and document the evidence.
Network Areas
Segment	Purpose
Executive Staff	Departmental devices and connectivity checks
Finance & Accounting	Separate departmental network
Manufacturing	Separate departmental network
Sales	Separate departmental network
DMZ	Separate area for server-facing network services in the proposed design
> The specific VLANs, routers, routing methods, security rules, and final IP assignments are not confirmed in the available project notes. Do not assume they were implemented without inspecting the saved lab.
Tools and Concepts
Cisco Packet Tracer: Creating and inspecting the network topology
IPv4 addressing and subnetting: Identifying each network and host
Default gateways: Understanding how devices reach destinations beyond their own subnet
Cisco CLI: Practicing device configuration modes
Ping: Verifying requested device-to-device and device-to-gateway connectivity
Documentation: Labels, screenshots, and troubleshooting records
My Process
1. Organizing the network
I worked on creating and labeling devices and departmental subnets. The assignment called for a clear topology showing where each department and the DMZ belonged.
2. Addressing and labeling
I reviewed the requirement to show each device's IP address and label each subnet with its network address and CIDR prefix. This would make the layout easier to check for mistakes.
3. Reviewing device configuration
I worked through Cisco Packet Tracer device and CLI configuration. One issue involved the `configure terminal` command, which prompted me to revisit the CLI's configuration modes and the device I was working on.
4. Checking a sample server configuration
During the work, I reviewed this example, not a verified final configuration:
Setting	Example value
IP address	`192.168.0.254`
Subnet mask	`255.255.255.0`
Default gateway	`192.168.0.1`
These values should not be presented as the actual final server settings without seeing the saved project.
5. Planning connectivity tests
The assignment called for these checks:
Executive Staff to Finance & Accounting
Executive Staff to its gateway
DMZ to its gateway
Manufacturing to its gateway
Sales to its gateway
The outcomes of those tests have not yet been independently verified. Screenshots or command output from the original project should be added before marking them as passed.
Troubleshooting Notes
Challenge: Cisco CLI command context  
While configuring a network device, I encountered an issue using `configure terminal`. This became an opportunity to review which device and CLI mode was active. The available notes do not confirm the exact fix or final command sequence.
Checks to document when reviewing the saved project:
Verify the assigned IP address and subnet mask on both sides of a test.
Check that the correct gateway is configured for each host.
Confirm links and interfaces are operational.
Verify the relevant routing configuration, if inter-subnet communication is required.
Record ping successes or failures with screenshots rather than assuming an outcome.
Verification Checklist
[ ] Original Packet Tracer `.pkt` file added to this folder
[ ] All five network areas visible in the topology
[ ] Every device labeled with its IP address
[ ] Each subnet labeled with network address/CIDR
[ ] Executive Staff to Finance & Accounting ping evidence
[ ] Executive Staff to gateway ping evidence
[ ] DMZ to gateway ping evidence
[ ] Manufacturing to gateway ping evidence
[ ] Sales to gateway ping evidence
[ ] Final addressing and connectivity results reviewed
Skills Practiced
Planning a departmental network topology
Organizing network segments and a DMZ
Working with IPv4 addresses, subnet masks, and gateways
Navigating Cisco configuration modes
Troubleshooting network reachability
Communicating technical results through documentation
Files and Evidence
Add these materials when available:
Original Packet Tracer project file (`.pkt`)
Screenshot of the full topology
Screenshots showing addressing and subnet labels
Screenshots of required ping results
Notes explaining any problems and how they were resolved
Takeaway
This lab helped me practice thinking about a network as several connected segments rather than a single group of devices. It also emphasized the need to keep addressing and labels organized, confirm gateway settings, and support connectivity claims with real test evidence.
---
Portfolio note: This README was prepared from previously discussed coursework d
