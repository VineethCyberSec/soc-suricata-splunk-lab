# SOC Home Lab - Suricata + Splunk + pfsense

## Overview
THis  Project demostrates a SOC home lab built using Suricata IDS and Splunk SEIM.

## Tools Used
- Suricata IDS
- Splunk Enterprise
- pfSense Firewall
- Nmap
- Ubuntu

## Network Setup
pfSense LAN  : 192.168.10.1
Ubuntu Suricata : 192.168.10.10

## Attack Simulation
Nmap scan performed:

nmap -A 192.168.10.1

## Detection
Suricata generated alerts:

ET SCAN Possible Nmap User-Agent Observed

## Investigation
Alerts were uploded and analyzed in Splunk.

Search Query:

index=main sourcetype=suricata

## Outcome
Successfully detected reconnaissance scanning activity using Suricata IDS and investigated alerts using splunk SEIM.
