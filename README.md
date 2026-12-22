# Cloud Services Provider (CSP) Management Portal

An Information Systems project at the Faculty of Computers and Information, Assiut University.

## Project Overview
Instead of a basic CRUD app, we simulated how a real data center operates—handling multi-tenant clients, physical servers, virtual machines, storage allocation, and automated disaster recovery using Microsoft Access, SQL, and VBA.

## Key Features

### 1. Database Architecture & Data Integrity (7 Tables)
- Normalized 3NF schema connecting Clients, Physical Servers, Virtual Machines, Storage Pools, Resource Allocations, Migration Logs, and Admins.
- Resolved two Many-to-Many (M:N) relationships via dedicated junction tables (linking VMs with Storage, and tracking VM migrations across hosts) alongside One-to-Many (1:M) relationships.
- Enforced strict Referential Integrity, Validation Rules, Input Masks, and Required constraints to prevent invalid data and orphan records.

### 2. 15 Dynamic & Action Queries (Zero Static SQL)
- Select (3): Runtime-parameterized queries to find available server capacity (by CPU, RAM, and safe temp), track emergency alerts, and pull per-client billing.
- Insert (3): Bound to unbound UI forms so admins onboard clients, provision VMs, and log failover events without touching raw tables.
- Update (3): Dynamic updates for live VM migration, thermal sensor readings, and emergency server status changes.
- Delete (3): Controlled decommissioning of expired VMs, detaching storage, and purging old logs.
- Aggregate (3): Using GROUP BY, SUM, AVG, and COUNT to calculate revenue per client, server load distribution, and average data center temperature.

### 3. Critical Thermal Auto-Failover Console (> 100°C)
- Built an automated emergency workflow: whenever a host crosses 100°C, the console identifies all running VMs on that node, logs the incident into a permanent migration audit trail, and migrates them to a healthy, cool server in two clicks.

### 4. Custom Admin Portal, Security & Reporting
- Built a unified multi-screen dashboard powered by VBA event handling and macros, displaying live KPIs (active servers, VMs, overheating alerts, and average temp).
- Secured access with a custom role-based login system using VBA DLookup verification against the Admins table, plus print-ready analytical reports for capacity, thermal health, and client billing.
- <img width="613" height="620" alt="Screenshot 2026-12-22 202550" src="https://github.com/user-attachments/assets/b2bae384-33f0-45f1-865c-a3567c296f1a" />
- <img width="1280" height="720" alt="photo_2026-12-22_20-04-44" src="https://github.com/user-attachments/assets/003f6574-abcd-41fb-be11-5fa3a30223ec" />


<img width="1280" height="720" alt="photo_2026-12-22_20-04-54" src="https://github.com/user-attachments/assets/e35b2bca-a618-4770-9788-a0361b15cc2b" />
<img width="1280" height="720" alt="photo_2026-12-22_20-05-00" src="https://github.com/user-attachments/assets/8f01aab2-d270-4a28-8978-673370bed896" />
<img width="1280" height="720" alt="photo_2026-12-22_20-05-05" src="https://github.com/user-attachments/assets/d9590f30-a424-444e-9b5d-ee63c479e059" />
<img width="1280" height="960" alt="photo_2026-12-22_20-05-10" src="https://github.com/user-attachments/assets/a1e8222d-eb57-4d68-b8fb-9393d8174177" />
<img width="1556" height="725" alt="Screenshot 2026-12-22 203328" src="https://github.com/user-attachments/assets/9e0d6e2c-afe6-4d88-bb51-011d8b4bbe2c" />
<img width="1557" height="743" alt="Screenshot 2026-12-22 203003" src="https://github.com/user-attachments/assets/16b97ccc-ea74-4868-b99e-651f31326d91" />
<img width="1566" height="736" alt="Screenshot 2026-12-22 202939" src="https://github.com/user-attachments/assets/59ab36ac-5098-4f15-97f3-478f8667fa0b" />

