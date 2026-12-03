# Automating NFS Server and Client Configuration Using Ansible on RHEL 9

[![Ansible](https://img.shields.io/badge/Ansible-2.14%2B-EE0000?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![OS](https://img.shields.io/badge/OS-RHEL%209-EE0000?logo=redhat&logoColor=white)](https://www.redhat.com/)
[![Cloud](https://img.shields.io/badge/Cloud-AWS%20EC2-232F3E?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> A role-based Ansible automation project that provisions and configures an **NFSv4 Server** and **NFS Client** across **RHEL 9 AWS EC2 instances**, complete with persistent mounts, firewall automation, validation checks, and real-world AWS troubleshooting.

---

## Table of Contents

1. [Project Title](#1-project-title)
2. [Project Overview](#2-project-overview)
3. [Project Objectives](#3-project-objectives)
4. [Key Features](#4-key-features)
5. [Technologies Used](#5-technologies-used)
6. [Infrastructure Architecture](#6-infrastructure-architecture)
7. [Project Architecture Diagram](#7-project-architecture-diagram)
8. [Ansible Project Directory Structure](#8-ansible-project-directory-structure)
9. [Infrastructure Requirements](#9-infrastructure-requirements)
10. [Prerequisites](#10-prerequisites)
11. [AWS Infrastructure Setup](#11-aws-infrastructure-setup)
12. [Ansible Configuration](#12-ansible-configuration)
13. [Inventory Configuration](#13-inventory-configuration)
14. [Variables Configuration](#14-variables-configuration)
15. [NFS Server Role Explanation](#15-nfs-server-role-explanation)
16. [NFS Client Role Explanation](#16-nfs-client-role-explanation)
17. [Jinja2 Template Explanation](#17-jinja2-template-explanation)
18. [Ansible Handlers](#18-ansible-handlers)
19. [Main Playbook Explanation](#19-main-playbook-explanation)
20. [Deployment Instructions](#20-deployment-instructions)
21. [Playbook Execution](#21-playbook-execution)
22. [Validation and Testing](#22-validation-and-testing)
23. [End-to-End Functional Testing](#23-end-to-end-functional-testing)
24. [Troubleshooting](#24-troubleshooting)
25. [Security Considerations](#25-security-considerations)
26. [Project Advantages](#26-project-advantages)
27. [Future Improvements](#27-future-improvements)
28. [Learning Outcomes](#28-learning-outcomes)
29. [Author](#29-author)

---

## 1. Project Title

**Automating NFS Server and Client Configuration Using Ansible on RHEL 9**

---

## 2. Project Overview

Manually configuring Network File System (NFS) shares across Linux servers involves installing packages, creating shared directories, editing `/etc/exports`, enabling `systemd` services, opening firewall ports, mounting shares on clients, and updating `/etc/fstab`—steps that are repetitive and error-prone.

This project automates the entire workflow from a single **Ansible Control Node** across two **Red Hat Enterprise Linux (RHEL) 9 AWS EC2** instances:

- **`server-A` (NFS Server):** Exports `/nfs_share` to the authorized VPC CIDR and opens NFS traffic through `firewalld`.
- **`server-B` (NFS Client):** Mounts the exported share at `/mnt/nfs_share` and configures persistent mounting across reboots.

The automation is structured with **Ansible Roles** (`nfs_server` and `nfs_client`), **Jinja2 templates**, **group variables**, and **handlers** so that every change is clean, modular, and repeatable.

---

## 3. Project Objectives

1. Install required NFS server and client packages (`nfs-utils`).
2. Create the shared directory (`/nfs_share`) on the NFS Server.
3. Configure `/etc/exports` dynamically using a Jinja2 template (`exports.j2`).
4. Start and enable the `nfs-server` and `firewalld` services.
5. Configure host firewall rules to allow NFS traffic.
6. Reload NFS exports automatically via an Ansible handler when `/etc/exports` changes.
7. Create the client mount point (`/mnt/nfs_share`) on the NFS Client.
8. Mount the remote NFS share automatically.
9. Configure persistent mounting in `/etc/fstab`.
10. Validate end-to-end file sharing between the NFS Server and Client without manually editing files on managed hosts.

---

## 4. Key Features

- **Role-Based Architecture:** Clean separation between `nfs_server` and `nfs_client` roles.
- **Dynamic Templating:** Generates `/etc/exports` from `roles/nfs_server/templates/exports.j2`.
- **Event-Driven Reloads:** Uses an Ansible handler (`Reload NFS exports`) to run `exportfs -rav` only when exports change.
- **Firewall Automation:** Installs, enables, and configures `firewalld` using `ansible.posix.firewalld`.
- **Persistent Client Mounting:** Uses `ansible.posix.mount` (`state: mounted`) to mount immediately and update `/etc/fstab`.
- **Idempotency:** Safe to re-run without breaking existing configuration.
- **Real Troubleshooting Included:** Includes `swap.yml` to resolve `rc: 137` out-of-memory failures on low-RAM EC2 instances and documents AWS Security Group port `2049` troubleshooting.

---

## 5. Technologies Used

| Category | Technology |
| :--- | :--- |
| **Configuration Management** | Ansible (`ansible-core` 2.14.18 tested in lab) |
| **Ansible Collections** | `ansible.builtin`, `ansible.posix` |
| **Operating System** | Red Hat Enterprise Linux (RHEL) 9 |
| **Cloud Platform** | Amazon Web Services (AWS EC2, VPC, Security Groups) |
| **File Sharing Protocol** | NFSv4 (TCP Port `2049`) |
| **Templating** | Jinja2 (`.j2`) |
| **Host Firewall** | `firewalld` |
| **Transport & Auth** | OpenSSH (EC2 `.pem` key-based authentication + `sudo`) |

---

## 6. Infrastructure Architecture

- **Ansible Control Node (RHEL 9 / Linux):** Runs playbooks and connects to managed nodes over SSH as `ec2-user`, escalating privileges with `sudo` to `root`.
- **NFS Server (`server-A`, RHEL 9 EC2):** Hosts `/nfs_share`, runs `nfs-server` and `firewalld`, and exports the directory to the VPC network range.
- **NFS Client (`server-B`, RHEL 9 EC2):** Mounts `server-A:/nfs_share` at `/mnt/nfs_share` over the AWS VPC private network.
- **AWS VPC Private Network:** Routes NFS traffic over private IPs (lab reference: server IP `172.31.7.202`, VPC CIDR `172.31.0.0/20`).

---

## 7. Project Architecture Diagram

```mermaid
flowchart TB
    AWS["AWS Cloud"] --> VPC["VPC / Private Network"]
    VPC --> Server["NFS Server<br/>server-A (RHEL 9 EC2)<br/>/nfs_share"]
    VPC --> Client["NFS Client<br/>server-B (RHEL 9 EC2)<br/>/mnt/nfs_share"]
    Server <-->|"NFS (TCP 2049) - Shared File Access"| Client

    Control["Ansible Control Node"] -->|"SSH Connectivity"| Playbook["Ansible Playbook (site.yml)"]
    Playbook --> Roles["Separate Roles"]
    Roles --> R1["nfs_server"]
    Roles --> R2["nfs_client"]
    R1 -.->|"Configures"| Server
    R2 -.->|"Configures"| Client
```

<details>
<summary>View Original Project Architecture & Tree Screenshots</summary>

| Architecture Diagram | Original Project Tree |
| :---: | :---: |
| ![Architecture](docs/screenshots/01-architecture.png) | ![Directory Structure](docs/screenshots/02-directory-structure.png) |

</details>

---

## 8. Ansible Project Directory Structure

```text
nfs-automation-ansible/
├── README.md
├── LICENSE
├── .gitignore
├── ansible.cfg
├── inventory
├── inventory.example
├── site.yml
├── swap.yml
├── group_vars/
│   ├── all.yml
│   └── all.yml.example
├── roles/
│   ├── nfs_server/
│   │   ├── defaults/
│   │   │   └── main.yml
│   │   ├── handlers/
│   │   │   └── main.yml
│   │   ├── meta/
│   │   │   └── main.yml
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   └── templates/
│   │       └── exports.j2
│   └── nfs_client/
│       ├── defaults/
│       │   └── main.yml
│       ├── meta/
│       │   └── main.yml
│       └── tasks/
│           └── main.yml
├── tests/
│   └── test.yml
└── docs/
    ├── architecture.md
    └── screenshots/
```

> **Note on Reconstructed Scaffolding:** In the original lab environment, `roles/nfs_server/{tasks/main.yml, templates/exports.j2, handlers/main.yml}`, `roles/nfs_client/tasks/main.yml`, `site.yml`, `swap.yml`, `ansible.cfg`, `inventory`, and `group_vars/all.yml` were captured in project screenshots. `defaults/main.yml` and `meta/main.yml` for both roles and `tests/test.yml` were reconstructed from those role variable references and validation outputs, and empty directories (`files/`, `roles/nfs_client/templates/`) were omitted to keep the repository clean.

---

## 9. Infrastructure Requirements

- **1× Ansible Control Node** (RHEL 9 / Linux with Python 3 and SSH access to managed nodes)
- **2× RHEL 9 EC2 Instances** inside the same AWS VPC:
  - `server-A` (NFS Server)
  - `server-B` (NFS Client)
- **Minimum Memory Note:** If using `t2.micro` / `t3.micro` (1 GB RAM), `dnf` package installation can trigger an out-of-memory kill (`rc: 137`). Use at least 2 GB RAM or run [`swap.yml`](swap.yml) first.

---

## 10. Prerequisites

On the **Ansible Control Node**:

1. **Ansible installed** (`ansible-core` 2.14+ recommended)
2. **`ansible.posix` collection installed** (required for `ansible.posix.firewalld` and `ansible.posix.mount`):
   ```bash
   ansible-galaxy collection install ansible.posix
   ```
3. **EC2 SSH private key (`.pem`)** stored securely outside the Git repository (e.g., `~/.ssh/your-ec2-key.pem` with `chmod 400`).
4. **Hostname or IP mapping** for `server-A` and `server-B` (either via `ansible_host` in `inventory` or entries in `/etc/hosts`).

---

## 11. AWS Infrastructure Setup

1. Launch two **RHEL 9** EC2 instances in the same **AWS VPC** (`server-A` and `server-B`).
2. Note the **private IP address** of `server-A` (used for `nfs_server_ip`) and your **VPC CIDR** (e.g., `172.31.0.0/20`, used for `nfs_network`).
3. Configure **AWS Security Group Inbound Rules**:
   - **NFS (`TCP 2049`):** Allow from your VPC CIDR (e.g., `172.31.0.0/20`) or the client security group.
   - **SSH (`TCP 22`):** Allow from your Ansible Control Node IP (restrict away from `0.0.0.0/0` in production).

![AWS Security Group Inbound Rules](docs/screenshots/19-aws-security-group.png)

---

## 12. Ansible Configuration

File: [`ansible.cfg`](ansible.cfg)

```ini
[defaults]
inventory = ./inventory
remote_user = ec2-user
ask_pass = false
private_key_file = ~/.ssh/your-ec2-key.pem
host_key_checking = false

[privilege_escalation]
become_method = sudo
become = true
become_user = root
```

- `inventory = ./inventory`: Points Ansible to the repository inventory without requiring absolute `/root/nfs_project/inventory` paths.
- `remote_user = ec2-user`: Matches the default RHEL 9 AMI user on AWS EC2.
- `[privilege_escalation]`: Enables passwordless `sudo` to `root` for package installation, directory creation, service management, and mounting.

---

## 13. Inventory Configuration

File: [`inventory`](inventory) (and [`inventory.example`](inventory.example))

```ini
[nfs_server]
server-A

[nfs_client]
server-B
```

- Grouping hosts into `[nfs_server]` and `[nfs_client]` allows `site.yml` to target each host with its dedicated role cleanly.
- If `server-A` and `server-B` are not resolved via `/etc/hosts` or DNS, copy [`inventory.example`](inventory.example) to `inventory` and set `ansible_host=<PRIVATE_IP>`.

---

## 14. Variables Configuration

File: [`group_vars/all.yml`](group_vars/all.yml) (and [`group_vars/all.yml.example`](group_vars/all.yml.example))

```yaml
---
nfs_server_ip: "<NFS_SERVER_PRIVATE_IP>"
nfs_share: "/nfs_share"
nfs_mount_point: "/mnt/nfs_share"
nfs_network: "<VPC_CIDR>"
nfs_mount_options: "rw,sync,hard"
```

| Variable | Description | Lab Reference Value |
| :--- | :--- | :--- |
| `nfs_server_ip` | Private IP of the NFS Server EC2 instance | `172.31.7.202` |
| `nfs_share` | Directory exported by `server-A` | `/nfs_share` |
| `nfs_mount_point` | Local mount path on `server-B` | `/mnt/nfs_share` |
| `nfs_network` | Authorized client CIDR in `/etc/exports` | `172.31.0.0/20` |
| `nfs_mount_options` | Mount options applied by client and saved in `/etc/fstab` | `rw,sync,hard` |

---

## 15. NFS Server Role Explanation

File: [`roles/nfs_server/tasks/main.yml`](roles/nfs_server/tasks/main.yml)

The `nfs_server` role automates seven tasks on `server-A`:

1. **Install NFS server package (`nfs-utils`):** Ensures NFS server utilities and kernel daemon tooling are installed.
2. **Install `firewalld`:** Ensures the host firewall package is present.
3. **Create NFS shared directory:** Creates `{{ nfs_server_share }}` (`/nfs_share`) owned by `root:root` with mode `0777`.
4. **Configure NFS exports:** Renders [`exports.j2`](roles/nfs_server/templates/exports.j2) to `/etc/exports` (`0644`) and notifies `Reload NFS exports`.
5. **Start and enable NFS server:** Ensures `nfs-server` is `started` and `enabled: true` across reboots.
6. **Start and enable `firewalld`:** Ensures `firewalld` is running and enabled at boot.
7. **Allow NFS through firewall:** Uses `ansible.posix.firewalld` (`service: nfs`, `permanent: true`, `immediate: true`, `state: enabled`).

---

## 16. NFS Client Role Explanation

File: [`roles/nfs_client/tasks/main.yml`](roles/nfs_client/tasks/main.yml)

The `nfs_client` role automates three tasks on `server-B`:

1. **Install NFS client package (`nfs-utils`):** Uses `ansible.builtin.dnf` to install NFS client mount helpers (`mount.nfs`).
2. **Create NFS mount point:** Uses `ansible.builtin.file` to create `{{ nfs_client_mount }}` (`/mnt/nfs_share`) with mode `0755`.
3. **Mount NFS share:** Uses `ansible.posix.mount` with `src: "{{ nfs_server_ip }}:{{ nfs_share }}"`, `fstype: nfs`, `opts: "{{ nfs_client_mount_options }}"`, and `state: mounted`—both mounting immediately and persisting the entry in `/etc/fstab`.

---

## 17. Jinja2 Template Explanation

File: [`roles/nfs_server/templates/exports.j2`](roles/nfs_server/templates/exports.j2)

```jinja2
{{ nfs_server_share }} {{ nfs_network }}({{ nfs_export_options }})
```

When rendered with the lab defaults (`nfs_server_share: "/nfs_share"`, `nfs_network: "172.31.0.0/20"`, `nfs_export_options: "rw,sync,no_subtree_check"`), `/etc/exports` becomes:

```text
/nfs_share 172.31.0.0/20(rw,sync,no_subtree_check)
```

Using a Jinja2 template prevents manual typos in `/etc/exports` and lets you change networks or permissions purely via variables.

---

## 18. Ansible Handlers

File: [`roles/nfs_server/handlers/main.yml`](roles/nfs_server/handlers/main.yml)

```yaml
---
- name: Reload NFS exports
  command:
    cmd: exportfs -rav
  changed_when: true
```

- **Why a handler?** Running `exportfs -rav` only executes when the `Configure NFS exports` task actually modifies `/etc/exports`. This preserves idempotency and avoids unnecessary export reloads on subsequent playbook runs.

---

## 19. Main Playbook Explanation

File: [`site.yml`](site.yml)

```yaml
---
- name: Configure NFS Server
  hosts: nfs_server
  become: true

  roles:
    - nfs_server

- name: Configure NFS Client
  hosts: nfs_client
  become: true

  roles:
    - nfs_client
```

Execution order matters: **Play 1** configures and starts the NFS Server first so that when **Play 2** runs on the NFS Client, the export is already live and mountable.

---

## 20. Deployment Instructions

Follow these steps on the **Ansible Control Node** to deploy the project from scratch:

1. **Install Ansible and the `ansible.posix` collection (Control Node):**
   ```bash
   sudo dnf install -y ansible-core
   ansible-galaxy collection install ansible.posix
   ```

2. **Clone the repository (Control Node):**
   ```bash
   git clone https://github.com/<your-github-username>/nfs-automation-ansible.git
   cd nfs-automation-ansible
   ```

3. **Configure SSH private-key authentication (Control Node):**
   ```bash
   chmod 400 ~/.ssh/your-ec2-key.pem
   ```
   Update `private_key_file` in `ansible.cfg` (or set `ansible_ssh_private_key_file` in `inventory`) to point to your `.pem` key outside the repo.

4. **Configure `inventory` (Control Node):**
   ```bash
   cp inventory.example inventory
   ```
   Edit `inventory` and replace `<NFS_SERVER_PRIVATE_IP>` and `<NFS_CLIENT_PRIVATE_IP>` with your EC2 private IPs (or keep `server-A` / `server-B` if mapped in `/etc/hosts`).

5. **Configure `group_vars/all.yml` (Control Node):**
   Edit `group_vars/all.yml` and set `nfs_server_ip` and `nfs_network` to your actual NFS Server private IP and AWS VPC CIDR.

6. **Verify Ansible configuration and SSH connectivity (Control Node):**
   ```bash
   ansible-config dump --only-changed
   ansible all -m ping
   ```
   Expected result: `"ping": "pong"` for both `server-A` and `server-B`.

   ![Ansible Connectivity Test](docs/screenshots/05-connectivity-ping.png)

---

## 21. Playbook Execution

From the **Ansible Control Node**:

1. **Dry-run (Check Mode) before applying changes:**
   ```bash
   ansible-playbook -C site.yml
   ```
   ![Playbook Execution Check Mode](docs/screenshots/12-playbook-execution.png)

2. **Apply the configuration:**
   ```bash
   ansible-playbook site.yml
   ```

3. *(Optional, if `server-B` hits OOM `rc: 137` during package installation)* **Create 2 GB swap first:**
   ```bash
   ansible-playbook swap.yml
   ansible-playbook site.yml
   ```

---

## 22. Validation and Testing

All validation commands below are executed from the **Ansible Control Node** targeting the respective hosts (or run via `ansible-playbook tests/test.yml`):

### Automated Verification Playbook (Control Node)
```bash
ansible-playbook tests/test.yml
```

### NFS Server Validation (Targeted at `nfs_server` / `server-A`)
```bash
ansible nfs_server -b -m shell -a "systemctl is-active nfs-server"
ansible nfs_server -b -m shell -a "exportfs -v"
ansible nfs_server -b -m shell -a "ls -ld /nfs_share"
```
Observed lab output:
- `systemctl is-active nfs-server` -> `active`
- `exportfs -v` -> `/nfs_share 172.31.0.0/20(sync,wdelay,hide,no_subtree_check,sec=sys,rw,secure,root_squash,no_all_squash)`
- `ls -ld /nfs_share` -> `drwxrwxrwx. 2 root root 22 ... /nfs_share`

![NFS Server Validation](docs/screenshots/13-server-validation.png)

### NFS Client Validation (Targeted at `nfs_client` / `server-B`)
```bash
ansible nfs_client -b -m shell -a "mount | grep nfs"
ansible nfs_client -b -m shell -a "df -h /mnt/nfs_share"
ansible nfs_client -b -m shell -a "grep nfs /etc/fstab"
```
Observed lab output:
- Mounted as `nfs4` (`vers=4.2`, `rw,relatime,sync,hard`)
- `df -h /mnt/nfs_share` shows `172.31.7.202:/nfs_share` mounted at `/mnt/nfs_share`
- `/etc/fstab` contains `172.31.7.202:/nfs_share /mnt/nfs_share nfs rw,sync,hard 0 0`

![NFS Client Validation](docs/screenshots/14-client-validation.png)

---

## 23. End-to-End Functional Testing

1. **Write a test file from the NFS Client (`server-B`)** via Control Node:
   ```bash
   ansible nfs_client -b -m shell -a "echo 'NFS Test From Ansible' > /mnt/nfs_share/test.txt"
   ```
2. **Verify the file appears on the NFS Server (`server-A`):**
   ```bash
   ansible nfs_server -b -m shell -a "cat /nfs_share/test.txt"
   ```
   Output: `NFS Test From Ansible`

![End-to-End Functional Test](docs/screenshots/15-functional-test.png)

---

## 24. Troubleshooting

### Issue 1: `MODULE FAILURE` / `rc: 137` During Package Installation (`dnf` OOM)
- **Symptom:** `TASK [nfs_client : Install NFS client package]` failed with `"Shared connection to server-b closed."` and `"rc": 137`.
- **Root Cause:** Low-memory EC2 instance ran out of RAM while `dnf` built its package metadata cache, causing the Linux kernel OOM killer (`SIGKILL` = `137`) to terminate the process.
- **Resolution:** Created and executed [`swap.yml`](swap.yml) to provision a 2 GB `/swapfile`, enable swap, and persist it in `/etc/fstab`, then re-ran `site.yml`.

| OOM Failure (`rc: 137`) | Swap Resolution Playbook (`swap.yml`) |
| :---: | :---: |
| ![OOM Error](docs/screenshots/16-troubleshooting-oom-error.png) | ![Swap Playbook](docs/screenshots/17-troubleshooting-swap-playbook.png) |

---

### Issue 2: `mount.nfs: Connection timed out` on Client
- **Symptom:** `TASK [nfs_client : Mount NFS share]` failed with `"Error mounting /mnt/nfs_share: mount.nfs: Connection timed out"`.
- **Root Cause:** Even though `firewalld` on `server-A` allowed the `nfs` service, the **AWS EC2 Security Group** attached to `server-A` did not allow inbound **TCP Port `2049`** from the VPC CIDR.
- **Resolution:** Added an inbound rule in the AWS Security Group allowing **NFS (TCP 2049)** from the VPC CIDR (`172.31.0.0/20`).

| Mount Timeout Error | AWS Security Group Fix |
| :---: | :---: |
| ![Mount Timeout](docs/screenshots/18-troubleshooting-nfs-timeout.png) | ![Security Group Rule](docs/screenshots/19-aws-security-group.png) |

---

## 25. Security Considerations

- **SSH Keys Never Committed:** `.gitignore` blocks `*.pem`, `*.key`, `*.ppk`, and vault files. Always keep your EC2 `.pem` key outside the repo (e.g., `~/.ssh/`).
- **Restrict SSH Ingress:** Avoid `0.0.0.0/0` for port `22` in production Security Groups; restrict SSH to your Control Node or bastion IP.
- **Least-Privilege NFS Permissions:** The lab sets `/nfs_share` to `mode: "0777"` for quick multi-user testing. In production, use dedicated UID/GID ownership and `0750` or `0770` permissions.
- **SSH Host Key Checking:** `host_key_checking = false` is convenient for short-lived lab EC2 instances; enable host key verification in production.
- **VPC-Scoped Exports:** `exports.j2` limits NFS access to `{{ nfs_network }}` rather than `*`.

---

## 26. Project Advantages

- **Full Automation:** Provisions both server and client with a single `ansible-playbook site.yml` command.
- **Consistency:** Eliminates manual configuration drift across hosts.
- **Idempotency:** Safe to execute repeatedly without breaking active mounts or exports.
- **Reusability & Maintainability:** Roles, variables, templates, and handlers are cleanly decoupled.

---

## 27. Future Improvements

- Add **Terraform** or AWS CloudFormation code to automate EC2, VPC, and Security Group provisioning end-to-end.
- Unify module syntax in `roles/nfs_server/tasks/main.yml` to FQCN (`ansible.builtin.dnf`, `ansible.builtin.file`, `ansible.builtin.template`, `ansible.builtin.systemd`).
- Add idempotency guards (`creates` / `swapon --show` check) to `mkswap` and `swapon` tasks in `swap.yml` and target `[nfs_client]` instead of hardcoded `server-B`.
- Support multiple NFS exports via a list variable in `exports.j2` and add Molecule / `ansible-lint` CI checks via GitHub Actions.

---

## 28. Learning Outcomes

- Designing modular **Ansible Roles** (`tasks`, `handlers`, `templates`, `defaults`, `meta`).
- Managing host firewalls (`firewalld`) and persistent Linux filesystems (`/etc/exports`, `/etc/fstab`) declaratively.
- Understanding how **AWS Security Groups** and OS-level `firewalld` work together for NFS (`TCP 2049`).
- Debugging real cloud infrastructure issues (`rc: 137` OOM handling with swap and NFS network timeouts).

---

## 29. Author

**Shobhit Yadav**  
DevOps & Cloud Automation Enthusiast  
LinkedIn: [www.linkedin.com/in/raoshobhityadav40](https://www.linkedin.com/in/raoshobhityadav40)
