📌 Project Description

This project implements a highly available and fault-tolerant web infrastructure using Ansible automation and industry-standard open-source technologies.

The solution is designed to eliminate single points of failure, ensure continuous service availability, and follow Infrastructure as Code (IaC) and DevOps best practices.

The architecture consists of:

A central Ansible Controller VM

Two backend Linux nodes

Automated deployment of Squid Proxy, HAProxy, Keepalived, and Apache Web Servers

All components are provisioned and configured automatically using Ansible playbooks and roles, making the infrastructure reproducible, scalable, and easy to maintain.

🎯 What This Project Solves

Ensures high availability for web applications

Distributes traffic evenly across backend servers

Provides automatic failover using a Virtual IP

Centralizes configuration and deployment

Simulates a real production HA environment

🏗️ Architecture Details
🔹 Controller Node

Hosts Ansible

Manages configuration of all nodes via SSH

Acts as the Squid Proxy server for outbound traffic

🔹 Backend Nodes (Node-01 & Node-02)

Run Apache HTTP Server

Act as HAProxy load balancers

Use Keepalived (VRRP) to manage a floating Virtual IP (VIP)

⚙️ Core Technologies & Roles
🔸 Ansible

Automates installation, configuration, and service management

Uses roles, handlers, and Jinja2 templates

Ensures idempotent and repeatable deployments

🔸 HAProxy

Acts as a Layer 7 load balancer

Forwards HTTP traffic to backend web servers

Improves performance and reliability

🔸 Keepalived

Implements VRRP

Manages a Virtual IP (VIP)

Automatically switches active node during failure

🔸 Squid Proxy

Controls outbound internet access

Centralizes traffic flow from managed nodes

Simulates enterprise network environments

🔄 High Availability & Failover

One node acts as MASTER

The second node acts as BACKUP

If the MASTER fails:

VIP moves automatically to BACKUP

HAProxy continues serving traffic

No service interruption occurs

🛡️ DevOps & Best Practices Applied

Infrastructure as Code (IaC)

Modular Ansible roles

Separation of concerns

Service health management

Automated recovery & failover

Production-like architecture

🧪 Testing & Validation

Website accessible through a single Virtual IP

Load balancing verified by refreshing requests

Failover tested by stopping Keepalived on active node

Continuous availability confirmed during node failure

🎯 Use Cases

DevOps & Cloud hands-on practice

High Availability architecture demonstration

ITI / academic graduation projects

Technical interviews & portfolio showcase

Linux system administration labs

🚀 Why This Project Is Important

This project reflects real-world enterprise scenarios where:

Downtime is unacceptable

Automation is mandatory

Systems must recover automatically

Scalability and reliability are critical

It demonstrates strong knowledge in:

Linux administration

Networking concepts

High availability design

Ansible automation

DevOps mindset

👨‍💻 Author

Abdelrhman Mohamed
Cloud & DevOps Engineer
📍 Egypt
