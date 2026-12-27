# Ansible Roles with Master and Slave Servers

## Project Overview
This project demonstrates configuration management and web server automation using Ansible Roles on AWS EC2 instances.

## Technologies Used
- AWS EC2
- Ansible
- Linux
- YAML
- Apache HTTP Server
- SSH

## Project Architecture
- Master Server: Runs Ansible playbooks.
- Slave Servers: Receive automated configuration from the master.
- Ansible Roles: Organize tasks into reusable components.

## Implementation
1. Launch EC2 master and slave instances.
2. Install Ansible on the master server.
3. Configure SSH connectivity.
4. Configure the Ansible inventory.
5. Create three Ansible roles: teja, sonu, and ammu.
6. Install and start the Apache web server.
7. Create web page content.
8. Execute the main playbook.
9. Access the web page through the slave server's public IP address.

## Expected Outcome
Automated web server configuration and deployment using Ansible Roles.

## Learning Outcomes
- AWS EC2 instance management
- Ansible inventory configuration
- SSH key-based authentication
- Ansible playbooks and roles
- Linux server automation
- Apache web server configuration

## Note
This repository documents the project implementation. Add your actual playbooks, configuration files, and execution screenshots.
