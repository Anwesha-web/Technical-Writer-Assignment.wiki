# Getting Started with A10 Control

## Overview

### What is A10 Control?

A10 Control is a centralized management platform for administering A10 Networks devices and services from a single interface. It simplifies operations such as onboarding devices, organizing infrastructure, provisioning clusters, and monitoring system health.

### Who Is It For?

A10 Control is designed for:

- Network Administrators  
- Infrastructure Engineers  
- Security Teams  
- Operations Teams  
- Enterprise and multi-tenant environments  

### Why Use It?

Organizations use A10 Control to:

- Centralize management of A10 devices  
- Reduce manual administrative effort  
- Improve visibility across infrastructure  
- Manage clusters and organizations efficiently  
- Scale operations with better control  

---

## Initial Setup Tasks

After deployment, perform the following first-time configuration tasks using the **controller-scope (super-admin)** account.

### Configure Core System Settings

Set up the following:

- DNS servers  
- NTP servers  
- Time zone  

These settings ensure accurate timestamps, proper name resolution, and reliable connectivity.

### Configure Email Server

Set up SMTP/email settings to enable:

- Alert notifications  
- System messages  
- Administrative communication  

### Configure License

Activate the A10 Control license using the license manager.

### Prepare Device Management

Using the **organization-scope** account:

- Create a cluster  
- Add devices  
- Create organizational units  
- Provision clusters to users or teams  

---

## Access & Login

### First-Time Login

1. Open a supported web browser  
2. Navigate to the A10 Control URL or IP address  
3. Enter administrator credentials  
4. Change the password if prompted  

### User Roles

Typical scopes include:

- **Controller Scope** – Full platform administration  
- **Organization Scope** – Cluster and device management within assigned organizations  

---

## Monitoring & Dashboards

A10 Control provides dashboards for monitoring your environment.

### High-Level Visibility Includes:

- Device health status  
- Cluster availability  
- Resource usage  
- Alerts and notifications  
- Operational summaries  

### Dashboard Benefits

Use dashboards to:

- Detect issues quickly  
- Review infrastructure health  
- Monitor trends over time  
- Improve response efficiency  

---

## Where to Go Next

After completing the initial setup, continue with the following areas.

### Administration

- Manage users and permissions  
- Configure role-based access  

### Operations

- Add additional devices  
- Expand cluster management  
- Organize business units or tenants  

### Monitoring

- Review alerts regularly  
- Customize dashboards  
- Track capacity and performance trends  

### Advanced Usage

- Explore automation capabilities  
- Integrate with enterprise workflows  
- Scale deployments as needed  