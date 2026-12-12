# Enterprise Data Center Design — Tier III Reference Architecture

![Data Center](https://img.shields.io/badge/Data_Center-7B1113?style=for-the-badge)
![OpenDCIM](https://img.shields.io/badge/OpenDCIM-C62828?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-7B1113?style=for-the-badge&logo=mysql&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-C62828?style=for-the-badge)
![Infrastructure](https://img.shields.io/badge/IT_Infrastructure-7B1113?style=for-the-badge)
![Virtualisation](https://img.shields.io/badge/Virtualisation-C62828?style=for-the-badge)
## Project Overview

Academic group project developed for the Data Center Technology course at IPLUSO — Instituto Politécnico da Lusofonia, as part of the Higher Professional Technical Course in IT Applications for Data Science.

The project focuses on the design and technical planning of a scalable, resilient and secure enterprise data center, using Tier III requirements as a reference.

The proposed infrastructure integrates physical architecture, networking, electrical redundancy, cooling, data storage, security, monitoring and operational management.

## Key Project Figures

| Indicator | Planned Value |
|---|---|
| Total floor area | 232 m² |
| Initial rack capacity | 20 racks |
| Future rack capacity | 40 racks |
| Rack height | 42U |
| Initial IT load | 160 kW |
| Future IT load | 320 kW |
| Target availability | 99.982% |
| Target PUE | 1.5–1.6 |
| Estimated implementation period | 12 weeks |
| Estimated total budget | €1,810,840 (including VAT) |
| Technical documentation | 72 pages |

## Infrastructure Architecture

### Physical Infrastructure

- Modular rack organisation and expansion planning
- Hot and cold aisle separation
- Raised floor infrastructure
- Dedicated electrical, telecommunications and monitoring areas
- Physical access control and fire protection planning

### Network Architecture

- Redundant internet service providers
- High-availability firewalls
- Redundant core switches
- Network segmentation using VLANs
- Dedicated networks for management, storage, virtualisation, backup, DMZ and monitoring
- IP addressing and logical network design

### Electrical Infrastructure

- N+1 electrical redundancy
- Three 160 kW UPS modules
- Two 650 kVA backup generators
- A/B power distribution
- Estimated UPS autonomy of 15 minutes
- Electrical capacity and consumption calculations

### Cooling and Energy Efficiency

- Precision HVAC systems
- N+1 cooling redundancy
- Thermal load calculations
- Temperature and humidity monitoring
- Power Usage Effectiveness (PUE) planning

### Servers, Storage and Backup

- Six virtualisation hosts
- Redundant SAN storage
- NAS infrastructure
- Dedicated backup appliance
- Centralised monitoring server
- Data availability and business continuity planning

## OpenDCIM Implementation

The project includes a practical implementation of the proposed infrastructure within openDCIM, configured in a local XAMPP environment using Apache and MySQL.

The implementation includes:

- Data center and room configuration
- Four initial rack rows
- Twenty physical rack representations
- Sixteen infrastructure devices
- Equipment positioning and organisation
- Infrastructure inventory export
- Capacity and occupancy monitoring

## Standards and References

The design considers the following technical standards and industry references:

- Uptime Institute Tier Standards
- ANSI/TIA-942
- ISO/IEC 27001
- ISO 22301
- EN 50600
- IEEE technical practices

These standards were used as design references. The project does not represent a formally certified or physically deployed data center.

## Technical Documentation

The complete 72-page report includes technical calculations, infrastructure diagrams, equipment inventories, OpenDCIM screenshots, implementation planning, budget estimates and technical references.

| Report Section | Pages |
|---|---|
| Technical Sizing | 7–8 |
| Standards and Compliance | 9 |
| Physical Architecture | 10–11 |
| OpenDCIM Inventory | 12–15 |
| Logical Network Architecture | 16–17 |
| Electrical Infrastructure | 18–19 |
| Cooling and Energy Efficiency | 20–21 |
| Servers, Storage and Backup | 22–25 |
| Physical and Logical Security | 26 |
| Monitoring and Operations | 27–28 |
| Implementation Schedule | 29 |
| Estimated Budget | 30–31 |
| Technical Appendices and Visual Evidence | 34–72 |

## Skills Demonstrated

- Data Center Infrastructure Management (DCIM)
- IT Infrastructure Planning
- Capacity Planning and Scalability
- Database-Backed Infrastructure Management
- Network Architecture and Segmentation
- Data Storage and Backup Infrastructure
- High Availability and Redundancy
- Business Continuity Planning
- Infrastructure Monitoring
- Energy Efficiency Analysis
- Technical and Financial Planning
- Technical Documentation
- Team Collaboration

## Language

The original academic report, technical diagrams and documentation are written in European Portuguese (PT-PT).

The original report has been preserved. This README provides an English overview for international accessibility.

## Authors

- [João Cara Nova](https://github.com/joaocaranova)
- Melvin Pires
- Alex Filho
- Hugo Pina

Academic Group Project — IPLUSO

June 2026

[LinkedIn — Melvin Pires](www.linkedin.com/in/melvin-pires-a44145280) · [GitHub](https://github.com/MelvinScientist)
