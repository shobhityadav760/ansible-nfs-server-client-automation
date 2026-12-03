# Infrastructure & Automation Architecture

This document explains the AWS infrastructure layout, Ansible role architecture, network security rules, and visual evidence from the deployment.

---

## 1. High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph AWS["AWS Cloud - VPC Private Network"]
        direction TB
        subgraph Control["Ansible Control Node (RHEL 9 / Linux)"]
            Repo["Project Root: site.yml + inventory + group_vars"]
            RoleSrv["Role: nfs_server"]
            RoleCli["Role: nfs_client"]
            Repo --> RoleSrv
            Repo --> RoleCli
        end

        subgraph Server["NFS Server - server-A (RHEL 9 EC2)"]
            ShareDir["Exported Directory: /nfs_share"]
            Exports["/etc/exports via exports.j2"]
            NFSD["nfs-server + firewalld"]
            Exports --> NFSD
            NFSD --> ShareDir
        end

        subgraph Client["NFS Client - server-B (RHEL 9 EC2)"]
            MountDir["Mount Point: /mnt/nfs_share"]
            Fstab["Persistent Mount: /etc/fstab"]
            MountDir --- Fstab
        end

        RoleSrv -- "SSH (Port 22 / sudo)" --> Server
        RoleCli -- "SSH (Port 22 / sudo)" --> Client
        ShareDir <-- "NFSv4 (TCP Port 2049)" --> MountDir
    end
```

---

## 2. Component Breakdown

| Component | Role / Host | Purpose |
| :--- | :--- | :--- |
| **Ansible Control Node** | Local / Control RHEL 9 | Runs `ansible-playbook site.yml` and connects to managed nodes over SSH using EC2 private key auth. |
| **NFS Server (`server-A`)** | `nfs_server` inventory group | Installs `nfs-utils` and `firewalld`, creates `/nfs_share`, configures `/etc/exports`, opens NFS in `firewalld`, and runs `nfs-server`. |
| **NFS Client (`server-B`)** | `nfs_client` inventory group | Installs `nfs-utils`, creates `/mnt/nfs_share`, mounts the remote NFS export, and persists the mount in `/etc/fstab`. |
| **AWS VPC & Security Group** | Private subnet / SG | Allows private intra-VPC NFS traffic on **TCP 2049** from the VPC CIDR (`172.31.0.0/20` in the lab) and SSH **TCP 22** from the Control Node. |

---

## 3. Execution Flow

1. **Inventory & Variables Loaded:** Ansible reads `ansible.cfg`, `inventory`, `group_vars/all.yml`, and each role's `defaults/main.yml`.
2. **Play 1 (`nfs_server`):**
   - Installs `nfs-utils` and `firewalld`.
   - Creates `/nfs_share` (`mode: "0777"`).
   - Renders `roles/nfs_server/templates/exports.j2` into `/etc/exports`.
   - Notifies handler `Reload NFS exports` (`exportfs -rav`) whenever `/etc/exports` changes.
   - Starts and enables `nfs-server` and `firewalld`, then permanently enables the `nfs` firewall service.
3. **Play 2 (`nfs_client`):**
   - Installs `nfs-utils` via `ansible.builtin.dnf`.
   - Creates `/mnt/nfs_share` (`mode: "0755"`).
   - Mounts `<nfs_server_ip>:/nfs_share` onto `/mnt/nfs_share` using `ansible.posix.mount` (`state: mounted`), which mounts the share immediately and writes the persistent entry to `/etc/fstab`.

---

## 4. Visual Evidence & Screenshot Walkthrough

| Step | Description | Screenshot |
| :--- | :--- | :--- |
| Architecture | Final ASCII architecture overview | [01-architecture.png](screenshots/01-architecture.png) |
| Directory Structure | Original role-based project layout (`tree`) | [02-directory-structure.png](screenshots/02-directory-structure.png) |
| Connectivity | `ansible all -m ping` success on `server-A` and `server-B` | [05-connectivity-ping.png](screenshots/05-connectivity-ping.png) |
| Playbook Execution | `ansible-playbook -C site.yml` check-mode verification | [12-playbook-execution.png](screenshots/12-playbook-execution.png) |
| Server Validation | `systemctl is-active nfs-server`, `exportfs -v`, `ls -ld /nfs_share` | [13-server-validation.png](screenshots/13-server-validation.png) |
| Client Validation | `mount \| grep nfs`, `df -h`, `grep nfs /etc/fstab` | [14-client-validation.png](screenshots/14-client-validation.png) |
| Functional Test | Writing on `server-B` and reading on `server-A` | [15-functional-test.png](screenshots/15-functional-test.png) |
| AWS Security Group | Inbound NFS TCP 2049 rule (AWS IDs redacted) | [19-aws-security-group.png](screenshots/19-aws-security-group.png) |
