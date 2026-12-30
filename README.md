# CCNA Lab 01: Switch Interface Troubleshooting

## Lab Overview

This lab simulates a network connectivity issue in a small office environment.

The objective was to investigate an administratively disabled switch interface, identify the cause, restore connectivity, and verify the interface status using Cisco IOS CLI commands.

## Tools Used

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switch
- 2 PCs
- Ethernet cables
- Cisco IOS CLI

## Network Scenario

An HR employee reports that their computer cannot connect to the office network.

As a Junior Network Engineer, my responsibility is to investigate the switch interface and identify the problem.

## Initial Troubleshooting

I executed:

```text
show ip interface brief
```

The output showed:

```text
FastEthernet0/1  administratively down  down
FastEthernet0/2  up                     up
```

### Problem Identified

FastEthernet0/1 was administratively disabled.

This prevented the interface from establishing an operational network connection.

## Troubleshooting and Resolution

I entered privileged EXEC mode:

```text
enable
```

Then entered global configuration mode:

```text
configure terminal
```

Selected the affected interface:

```text
interface fastEthernet 0/1
```

Enabled the interface:

```text
no shutdown
```

## Verification

After applying the configuration, I checked the interface status again:

```text
show ip interface brief
```

Result:

```text
FastEthernet0/1  up  up
FastEthernet0/2  up  up
```

The switch also generated link and line protocol up notifications.

## Root Cause

The switch interface was administratively disabled.

## Resolution

The interface was re-enabled using the `no shutdown` command.

## Key Learning Outcomes

- Understood User EXEC and Privileged EXEC modes.
- Practiced navigating Cisco IOS configuration modes.
- Learned the difference between administratively down and down/down.
- Used CLI commands to investigate interface status.
- Restored an administratively disabled interface.
- Verified the result after making changes.

## Additional Troubleshooting Knowledge

A down/down interface can indicate:

- Disconnected Ethernet cable
- Faulty Ethernet cable
- Disabled PC network adapter
- Powered-off connected device
- Physical interface problems

A down/down status alone does not prove that the cable or switch is faulty.

## Lab Status

Completed: Administrative shutdown troubleshooting

Verified: FastEthernet0/1 returned to up/up status

IP connectivity testing: Not yet documented

## Learning Reference

Jeremy's IT Lab - CCNA 200-301

Day 4: Introduction to Cisco IOS CLI

## Career Objective

Develop practical networking, Cisco IOS CLI, and troubleshooting skills for entry-level Network Engineer and NOC positions.
