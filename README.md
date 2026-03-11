# Ansible Nginx + DHCP lab
## Description

Ce projet automatise la configuration de deux server avec ansible :

- server1 : Nginx Web Server
- server2 : DHCP Server

## Architecture

VM Admin (Ansible)
|
|--Serve1 --> Nginx
|
|--Serve2 --> DHCP

## Technologie

- Ansible
- Ubuntu desktop
- VMware Workstation 25H2

## Execution

```Bash
ansible-playbook -i inventory/hosts.yml playbooks/setup_server.yml
