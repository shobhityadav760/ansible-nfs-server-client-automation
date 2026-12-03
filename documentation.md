# Detailed File-by-File Technical Documentation

**Project:** Automating NFS Server and Client Configuration Using Ansible on RHEL 9  
**Author:** Shobhit Yadav ([www.linkedin.com/in/raoshobhityadav40](https://www.linkedin.com/in/raoshobhityadav40))

This document provides a complete, standalone, line-by-line explanation of **every file** in the `nfs-automation-ansible` repository—what each file contains, how every setting and task works, and why each choice was made.

---

## Table of Contents

1. [End-to-End Execution & Variable Flow](#1-end-to-end-execution--variable-flow)
2. [`ansible.cfg` — Ansible Behavior & SSH Privilege Escalation](#2-ansiblecfg--ansible-behavior--ssh-privilege-escalation)
3. [`inventory` & `inventory.example` — Target Host Grouping](#3-inventory--inventoryexample--target-host-grouping)
4. [`group_vars/all.yml` & `group_vars/all.yml.example` — Shared Environment Variables](#4-group_varsallyml--group_varsallymlexample--shared-environment-variables)
5. [`site.yml` — Main Orchestration Playbook](#5-siteyml--main-orchestration-playbook)
6. [`swap.yml` — Low-Memory Swap Troubleshooting Playbook](#6-swapyml--low-memory-swap-troubleshooting-playbook)
7. [`roles/nfs_server/` — Complete NFS Server Role Breakdown](#7-rolesnfs_server--complete-nfs-server-role-breakdown)
   - [`roles/nfs_server/defaults/main.yml`](#71-rolesnfs_serverdefaultsmainyml)
   - [`roles/nfs_server/tasks/main.yml`](#72-rolesnfs_servertasksmainyml)
   - [`roles/nfs_server/templates/exports.j2`](#73-rolesnfs_servertemplatesexportsj2)
   - [`roles/nfs_server/handlers/main.yml`](#74-rolesnfs_serverhandlersmainyml)
   - [`roles/nfs_server/meta/main.yml`](#75-rolesnfs_servermetamainyml)
8. [`roles/nfs_client/` — Complete NFS Client Role Breakdown](#8-rolesnfs_client--complete-nfs-client-role-breakdown)
   - [`roles/nfs_client/defaults/main.yml`](#81-rolesnfs_clientdefaultsmainyml)
   - [`roles/nfs_client/tasks/main.yml`](#82-rolesnfs_clienttasksmainyml)
   - [`roles/nfs_client/meta/main.yml`](#83-rolesnfs_clientmetamainyml)
9. [`tests/test.yml` — Automated Post-Deployment Verification](#9-teststestyml--automated-post-deployment-verification)
10. [`.gitignore` & `LICENSE` — Repository Security & Licensing](#10-gitignore--license--repository-security--licensing)
11. [`docs/` — Architecture Documentation & Evidence Screenshots](#11-docs--architecture-documentation--evidence-screenshots)
12. [Validation & Troubleshooting Commands Explained](#12-validation--troubleshooting-commands-explained)

---

## 1. End-to-End Execution & Variable Flow

When you execute `ansible-playbook site.yml` from the repository root, Ansible processes files in a strict order:

1. **Configuration Discovery:** Ansible reads `ansible.cfg` in the current working directory to locate `./inventory`, set `ec2-user` as the SSH user, point to the private key, and enable `sudo` privilege escalation.
2. **Inventory Parsing:** Ansible loads `inventory`, mapping `server-A` to the `[nfs_server]` group and `server-B` to the `[nfs_client]` group.
3. **Group Variables Loading:** Ansible loads `group_vars/all.yml` for every host in the inventory, making `nfs_server_ip`, `nfs_share`, `nfs_mount_point`, `nfs_network`, and `nfs_mount_options` available globally.
4. **Play 1 (`nfs_server` on `server-A`):**
   - Loads role defaults from `roles/nfs_server/defaults/main.yml` (lowest precedence, overridden if defined higher up).
   - Executes all 7 tasks in `roles/nfs_server/tasks/main.yml`.
   - Renders `roles/nfs_server/templates/exports.j2` into `/etc/exports`.
   - If `/etc/exports` was created or modified, queues the handler `Reload NFS exports` from `roles/nfs_server/handlers/main.yml` and executes `exportfs -rav` at the end of Play 1.
5. **Play 2 (`nfs_client` on `server-B`):**
   - Loads role defaults from `roles/nfs_client/defaults/main.yml`.
   - Executes all 3 tasks in `roles/nfs_client/tasks/main.yml`: installs `nfs-utils`, creates `/mnt/nfs_share`, and mounts `{{ nfs_server_ip }}:{{ nfs_share }}` persistently via `/etc/fstab`.
6. **Optional Verification (`tests/test.yml`):**
   - Checks `nfs-server` service state, `exportfs -v`, `/nfs_share` directory status, client `df -h` mount output, and `/etc/fstab` persistence.

---

## 2. `ansible.cfg` — Ansible Behavior & SSH Privilege Escalation

### File Contents
```ini
[defaults]
# Relative path to the inventory file in this repository
# (Original lab environment used: /root/nfs_project/inventory)
inventory = ./inventory
remote_user = ec2-user
ask_pass = false

# Path to your EC2 SSH private key stored securely outside the repository
# NEVER commit .pem files to Git
private_key_file = ~/.ssh/your-ec2-key.pem

# Disabled in lab setup for ephemeral EC2 hosts; enable in production
host_key_checking = false

[privilege_escalation]
become_method = sudo
become = true
become_user = root
```

### Detailed Line-by-Line Explanation

| Setting | Section | What It Does & Why It Is Needed |
| :--- | :--- | :--- |
| `inventory = ./inventory` | `[defaults]` | Tells Ansible to automatically use the `inventory` file in the repository root so you do not have to pass `-i inventory` on every command. Changed from `/root/nfs_project/inventory` so the repo works on any machine. |
| `remote_user = ec2-user` | `[defaults]` | Default SSH login user for official RHEL 9 AWS EC2 AMIs. |
| `ask_pass = false` | `[defaults]` | Disables interactive SSH password prompts because EC2 uses asymmetric SSH key pairs. |
| `private_key_file = ~/.ssh/your-ec2-key.pem` | `[defaults]` | Points Ansible to your private key stored safely in `~/.ssh/` outside the Git directory (replacing the lab's local `.pem` file). |
| `host_key_checking = false` | `[defaults]` | Prevents SSH from halting playbook runs with `"Are you sure you want to continue connecting (yes/no)?"` on newly created EC2 hosts. Enable (`true`) in production to prevent MITM attacks. |
| `become_method = sudo` | `[privilege_escalation]` | Uses `sudo` to elevate privileges on managed RHEL 9 hosts. |
| `become = true` | `[privilege_escalation]` | Enables privilege escalation globally so tasks can install packages, write `/etc/exports`, start `systemd` services, and mount filesystems. |
| `become_user = root` | `[privilege_escalation]` | Specifies `root` as the target escalated account. |

---

## 3. `inventory` & `inventory.example` — Target Host Grouping

### `inventory` Contents
```ini
[nfs_server]
server-A

[nfs_client]
server-B
```

### `inventory.example` Contents
```ini
[nfs_server]
server-A ansible_host=<NFS_SERVER_PRIVATE_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/your-ec2-key.pem

[nfs_client]
server-B ansible_host=<NFS_CLIENT_PRIVATE_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/your-ec2-key.pem
```

### Detailed Explanation
- **`[nfs_server]` and `[nfs_client]`:** INI-style host groups. `site.yml` targets group names (`hosts: nfs_server` and `hosts: nfs_client`) rather than hardcoded hostnames, allowing you to scale from 1 client to multiple clients by adding hosts under `[nfs_client]`.
- **`server-A` and `server-B`:** Logical host aliases used in the original lab. On the original Control Node, `/etc/hosts` or `~/.ssh/config` resolved `server-A` and `server-B` to EC2 IPs.
- **Why `inventory.example` exists:** Anyone cloning the repository can copy `inventory.example` to `inventory` and fill in `ansible_host=<PRIVATE_IP>` directly without editing `/etc/hosts` on their Control Node.

---

## 4. `group_vars/all.yml` & `group_vars/all.yml.example` — Shared Environment Variables

### `group_vars/all.yml` Contents
```yaml
---
nfs_server_ip: "<NFS_SERVER_PRIVATE_IP>"
nfs_share: "/nfs_share"
nfs_mount_point: "/mnt/nfs_share"
nfs_network: "<VPC_CIDR>"
nfs_mount_options: "rw,sync,hard"
```

### Detailed Variable-by-Variable Explanation

| Variable | Original Lab Value | Role / File Consuming It | Detailed Purpose |
| :--- | :--- | :--- | :--- |
| `nfs_server_ip` | `"172.31.7.202"` | `roles/nfs_client/tasks/main.yml` | Private IPv4 address of `server-A`. Used in `src: "{{ nfs_server_ip }}:{{ nfs_share }}"` to mount over the AWS VPC private network (avoiding public IP bandwidth costs and exposure). |
| `nfs_share` | `"/nfs_share"` | `roles/nfs_server/defaults/main.yml` & `roles/nfs_client/tasks/main.yml` | Absolute directory path exported by the NFS server. |
| `nfs_mount_point` | `"/mnt/nfs_share"` | `roles/nfs_client/defaults/main.yml` | Local directory on the NFS client where the remote NFS export is attached. |
| `nfs_network` | `"172.31.0.0/20"` | `roles/nfs_server/templates/exports.j2` | CIDR range authorized to mount the export in `/etc/exports`. Restricts NFS access strictly to hosts inside the AWS VPC. |
| `nfs_mount_options` | `"rw,sync,hard"` | `roles/nfs_client/defaults/main.yml` | Client mount flags:<br>- `rw`: Read-write filesystem access.<br>- `sync`: Server commits data to storage before replying to write requests (prevents silent corruption).<br>- `hard`: Client retries indefinitely if the NFS server temporarily becomes unreachable (prevents data loss compared to `soft`). |

---

## 5. `site.yml` — Main Orchestration Playbook

### File Contents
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

### Detailed Explanation
- **Document start (`---`):** Standard YAML header indicating the start of a YAML document.
- **Play 1 (`Configure NFS Server`):**
  - `hosts: nfs_server`: Targets all hosts in `[nfs_server]` (`server-A`).
  - `become: true`: Runs tasks as `root`.
  - `roles: - nfs_server`: Executes the `roles/nfs_server` role completely (including flushing its handlers at the end of Play 1).
- **Play 2 (`Configure NFS Client`):**
  - `hosts: nfs_client`: Targets all hosts in `[nfs_client]` (`server-B`).
  - `roles: - nfs_client`: Executes `roles/nfs_client` **only after** Play 1 finishes—ensuring `/nfs_share` is exported and firewall port `2049` is open before the client tries to mount.

---

## 6. `swap.yml` — Low-Memory Swap Troubleshooting Playbook

### File Contents
```yaml
---
# Troubleshooting playbook used when dnf failed with exit code 137 (OOM) on server-B.
- name: Creating the swap
  hosts: server-B
  become: true

  tasks:

    - name: Create swap file
      ansible.builtin.command:
        cmd: dd if=/dev/zero of=/swapfile bs=1M count=2048
        creates: /swapfile

    - name: Set swap file permissions
      ansible.builtin.file:
        path: /swapfile
        owner: root
        group: root
        mode: '0600'

    - name: Format swap file
      ansible.builtin.command:
        cmd: mkswap /swapfile

    - name: Enable swap
      ansible.builtin.command:
        cmd: swapon /swapfile

    - name: Add swap to fstab
      ansible.builtin.mount:
        path: none
        src: /swapfile
        fstype: swap
        opts: sw
        state: present
```

### Detailed Explanation
- **Why this file exists:** During deployment, `server-B` ran out of RAM while `dnf` loaded RHEL 9 repository metadata, causing the kernel OOM killer to terminate the process (`rc: 137` / `SIGKILL`). Adding a 2 GB swap file resolved the memory bottleneck.
- **Task Breakdown:**
  1. **Create swap file:** Uses `dd` to allocate 2048 × 1 MB blocks (2 GB) of zeros to `/swapfile`. `creates: /swapfile` skips execution if `/swapfile` already exists.
  2. **Set swap file permissions:** Restricts `/swapfile` to `0600` (`root` read/write only), which `swapon` requires for security.
  3. **Format swap file:** Writes the Linux swap signature with `mkswap /swapfile`.
  4. **Enable swap:** Activates `/swapfile` immediately in kernel memory with `swapon /swapfile`.
  5. **Add swap to fstab:** Writes `/swapfile none swap sw 0 0` into `/etc/fstab` using `ansible.builtin.mount` (`state: present`) so swap persists across reboots.

---

## 7. `roles/nfs_server/` — Complete NFS Server Role Breakdown

### 7.1 `roles/nfs_server/defaults/main.yml`
```yaml
---
# Default variables for nfs_server role.
# Reconstructed from role variable references (tasks/main.yml, exports.j2) and
# PDF validation output (exportfs -v), as defaults/main.yml was not printed in the PDF.
nfs_server_package: nfs-utils
nfs_server_share: "{{ nfs_share | default('/nfs_share') }}"
nfs_export_options: "rw,sync,no_subtree_check"
```
- **`nfs_server_package: nfs-utils`**: Package name on RHEL 9 that provides `rpc.nfsd`, `exportfs`, and `nfs-server.service`.
- **`nfs_server_share: "{{ nfs_share | default('/nfs_share') }}"`**: Bridges `nfs_share` from `group_vars/all.yml` to `nfs_server_share` used in `tasks/main.yml` and `exports.j2`, falling back to `/nfs_share` if `nfs_share` is unset.
- **`nfs_export_options: "rw,sync,no_subtree_check"`**:
  - `rw`: Allows read and write operations from authorized clients.
  - `sync`: Replies to NFS requests only after changes are committed to disk.
  - `no_subtree_check`: Disables subtree checking on exported directories, improving reliability and matching the lab `exportfs -v` output (`no_subtree_check`).

---

### 7.2 `roles/nfs_server/tasks/main.yml`
```yaml
---
- name: Install NFS server package
  yum:
    name: "{{ nfs_server_package }}"
    state: present

- name: Install firewalld
  yum:
    name: firewalld
    state: present

- name: Create NFS shared directory
  file:
    path: "{{ nfs_server_share }}"
    state: directory
    owner: root
    group: root
    mode: "0777"

- name: Configure NFS exports
  template:
    src: exports.j2
    dest: /etc/exports
    owner: root
    group: root
    mode: "0644"
  notify: Reload NFS exports

- name: Start and enable NFS server
  systemd:
    name: nfs-server
    state: started
    enabled: true

- name: Start and enable firewalld
  systemd:
    name: firewalld
    state: started
    enabled: true

- name: Allow NFS through firewall
  ansible.posix.firewalld:
    service: nfs
    permanent: true
    immediate: true
    state: enabled
```

#### Task-by-Task Deep Dive
1. **Install NFS server package (`yum`):** Ensures `nfs-utils` is installed (`state: present`). On RHEL 9, `yum` is symlinked to `dnf`, so Ansible handles it cleanly.
2. **Install firewalld (`yum`):** Ensures `firewalld` is present in case a minimal RHEL 9 AMI lacks it.
3. **Create NFS shared directory (`file`):** Creates `/nfs_share` owned by `root:root` with mode `"0777"` (`rwxrwxrwx`) so client writes work smoothly during lab testing (note: tighten permissions in production).
4. **Configure NFS exports (`template`):** Evaluates `roles/nfs_server/templates/exports.j2` and writes `/etc/exports` (`0644`). Because `notify: Reload NFS exports` is attached, Ansible triggers the handler **only** if `/etc/exports` actually changed.
5. **Start and enable NFS server (`systemd`):** Starts `nfs-server` immediately (`state: started`) and enables it on system boot (`enabled: true`).
6. **Start and enable firewalld (`systemd`):** Ensures `firewalld` is running before attempting firewall rule updates.
7. **Allow NFS through firewall (`ansible.posix.firewalld`):**
   - `service: nfs`: Uses firewalld's built-in `nfs` service definition (TCP port `2049`).
   - `permanent: true`: Saves the rule across reboots.
   - `immediate: true`: Applies the rule right away to the running firewall without needing a separate reload task.
   - `state: enabled`: Opens the port.

---

### 7.3 `roles/nfs_server/templates/exports.j2`
```jinja2
{{ nfs_server_share }} {{ nfs_network }}({{ nfs_export_options }})
```
- **How Jinja2 renders this:** When `nfs_server_share=/nfs_share`, `nfs_network=172.31.0.0/20`, and `nfs_export_options=rw,sync,no_subtree_check`, `/etc/exports` becomes:
  ```text
  /nfs_share 172.31.0.0/20(rw,sync,no_subtree_check)
  ```
- **Important syntax detail:** In `/etc/exports`, there must be **no space** between the network CIDR (`{{ nfs_network }}`) and the opening parenthesis `(`. A space there causes NFS to treat the options as applying to all hosts (`*`) with default read-only permissions—a classic NFS pitfall avoided here.

---

### 7.4 `roles/nfs_server/handlers/main.yml`
```yaml
---
- name: Reload NFS exports
  command:
    cmd: exportfs -rav
  changed_when: true
```
- **`name: Reload NFS exports`:** Must match the `notify:` string in `tasks/main.yml` character-for-character.
- **`exportfs -rav` flags:**
  - `-r`: Re-export all directories listed in `/etc/exports` and remove stale exports.
  - `-a`: Export or unexport all directories.
  - `-v`: Verbose output showing the active export table.
- **`changed_when: true`:** Explicitly marks the handler execution as a state change in Ansible's recap whenever it is notified.

---

### 7.5 `roles/nfs_server/meta/main.yml`
```yaml
---
# Reconstructed role metadata (meta/main.yml was not printed in the PDF).
galaxy_info:
  role_name: nfs_server
  author: Shobhit Yadav
  description: Configures an NFS server with firewalld on RHEL 9
  license: MIT
  min_ansible_version: "2.14"
  platforms:
    - name: EL
      versions:
        - "9"

dependencies: []
```
- Standard Ansible Galaxy role metadata documenting OS compatibility (`EL 9` / RHEL 9), license, minimum Ansible version (`2.14`), and empty role dependencies (`dependencies: []`).

---

## 8. `roles/nfs_client/` — Complete NFS Client Role Breakdown

### 8.1 `roles/nfs_client/defaults/main.yml`
```yaml
---
# Default variables for nfs_client role.
# Reconstructed from role variable references (tasks/main.yml) and group_vars/all.yml,
# as defaults/main.yml was not printed in the PDF.
nfs_client_package: nfs-utils
nfs_client_mount: "{{ nfs_mount_point | default('/mnt/nfs_share') }}"
nfs_client_mount_options: "{{ nfs_mount_options | default('rw,sync,hard') }}"
```
- **`nfs_client_package: nfs-utils`**: Installs `/sbin/mount.nfs` and NFSv4 client support on RHEL 9.
- **`nfs_client_mount`**: Bridges `nfs_mount_point` from `group_vars/all.yml` to `nfs_client_mount`.
- **`nfs_client_mount_options`**: Bridges `nfs_mount_options` from `group_vars/all.yml` to `nfs_client_mount_options`.

---

### 8.2 `roles/nfs_client/tasks/main.yml`
```yaml
---
- name: Install NFS client package
  ansible.builtin.dnf:
    name: "{{ nfs_client_package }}"
    state: present

- name: Create NFS mount point
  ansible.builtin.file:
    path: "{{ nfs_client_mount }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Mount NFS share
  ansible.posix.mount:
    path: "{{ nfs_client_mount }}"
    src: "{{ nfs_server_ip }}:{{ nfs_share }}"
    fstype: nfs
    opts: "{{ nfs_client_mount_options }}"
    state: mounted
```

#### Task-by-Task Deep Dive
1. **Install NFS client package (`ansible.builtin.dnf`):** Uses the native RHEL 9 DNF package manager module (FQCN) to install `nfs-utils`.
2. **Create NFS mount point (`ansible.builtin.file`):** Creates `/mnt/nfs_share` (`0755`, owned by `root:root`) before mounting.
3. **Mount NFS share (`ansible.posix.mount`):**
   - `path`: Local directory `/mnt/nfs_share`.
   - `src`: Remote export `<nfs_server_ip>:/nfs_share`.
   - `fstype: nfs`: Filesystem type (negotiates NFSv4.2 by default on RHEL 9).
   - `opts`: Mount options (`rw,sync,hard`).
   - `state: mounted`: Performs **two actions atomically**—ensures the NFS share is actively mounted now **and** writes/maintains the entry in `/etc/fstab` so the mount automatically reconnects after an EC2 reboot. (By contrast, `state: present` would only edit `/etc/fstab` without mounting immediately.)

---

### 8.3 `roles/nfs_client/meta/main.yml`
```yaml
---
# Reconstructed role metadata (meta/main.yml was not printed in the PDF).
galaxy_info:
  role_name: nfs_client
  author: Shobhit Yadav
  description: Configures an NFS client and persistent mount on RHEL 9
  license: MIT
  min_ansible_version: "2.14"
  platforms:
    - name: EL
      versions:
        - "9"

dependencies: []
```
- Documents platform compatibility (`EL 9`), author, and role independence (`dependencies: []`).

---

## 9. `tests/test.yml` — Automated Post-Deployment Verification

### File Contents
```yaml
---
# Verification playbook for NFS Server and NFS Client deployment.
# Run with: ansible-playbook tests/test.yml

- name: Validate NFS Server configuration
  hosts: nfs_server
  become: true
  gather_facts: false

  tasks:
    - name: Verify nfs-server service is active
      ansible.builtin.command:
        cmd: systemctl is-active nfs-server
      changed_when: false
      register: nfs_service_status

    - name: Verify NFS export is active
      ansible.builtin.command:
        cmd: exportfs -v
      changed_when: false
      register: nfs_export_list

    - name: Check shared directory exists
      ansible.builtin.stat:
        path: "{{ nfs_share | default('/nfs_share') }}"
      register: share_stat

    - name: Assert shared directory exists
      ansible.builtin.assert:
        that:
          - nfs_service_status.stdout == "active"
          - nfs_share | default('/nfs_share') in nfs_export_list.stdout
          - share_stat.stat.exists and share_stat.stat.isdir

- name: Validate NFS Client mount and persistence
  hosts: nfs_client
  become: true
  gather_facts: false

  tasks:
    - name: Verify NFS share is mounted
      ansible.builtin.command:
        cmd: "df -h {{ nfs_mount_point | default('/mnt/nfs_share') }}"
      changed_when: false
      register: nfs_mount_df

    - name: Verify persistent mount entry in /etc/fstab
      ansible.builtin.command:
        cmd: grep nfs /etc/fstab
      changed_when: false
      register: nfs_fstab_check

    - name: Assert client mount and fstab entry are present
      ansible.builtin.assert:
        that:
          - nfs_mount_point | default('/mnt/nfs_share') in nfs_mount_df.stdout
          - nfs_mount_point | default('/mnt/nfs_share') in nfs_fstab_check.stdout
```

### Detailed Explanation
- **`gather_facts: false`:** Speeds up verification since system facts aren't needed for assertion checks.
- **`changed_when: false`:** Marks read-only check commands (`systemctl is-active`, `exportfs -v`, `df -h`, `grep`) as `ok` rather than `changed`.
- **`ansible.builtin.assert`:** Fails the test playbook loudly if any expected condition (`active` daemon, active export, directory present, active mount, or `/etc/fstab` entry) is missing.

---

## 10. `.gitignore` & `LICENSE` — Repository Security & Licensing

### `.gitignore` Rules Explained
- **Private Keys (`*.pem`, `*.key`, `*.ppk`, `*id_rsa*`, `*id_ed25519*`, `.ssh/`):** Guarantees EC2 `.pem` keys are never pushed to GitHub.
- **Secrets (`.vault_pass*`, `*vault*.yml`, `.env`, `.env.*`):** Prevents accidental credential commits while `!group_vars/all.yml` ensures the sanitized variables file stays tracked.
- **Runtime & OS Noise (`*.retry`, `*.log`, `.ansible/`, `.DS_Store`, `*.swp`, `.vscode/`, `.idea/`):** Keeps commits clean across macOS and Linux environments.

### `LICENSE`
- Standard **MIT License** allowing recruiters, peers, and fellow engineers to inspect, fork, and learn from the code with attribution.

---

## 11. `docs/` — Architecture Documentation & Evidence Screenshots

- **`docs/architecture.md`:** Contains the full Mermaid topology diagram, component table, execution flow, and curated screenshot index.
- **`docs/screenshots/` (`01` through `19`):** High-resolution screenshots extracted directly from the original project report covering:
  - Architecture & tree (`01`–`02`)
  - Configuration, inventory, connectivity, and variables (`03`–`06`)
  - Role tasks, template, handler, and `site.yml` (`07`–`11`)
  - Check-mode execution (`12`)
  - Server validation, client validation, and end-to-end file sharing (`13`–`15`)
  - Real AWS troubleshooting (`16`–`19`, with AWS Account ID, Security Group ID, and rule IDs redacted in `19-aws-security-group.png`).

---

## 12. Validation & Troubleshooting Commands Explained

| Command (Run on Control Node) | Target | What It Verifies |
| :--- | :--- | :--- |
| `ansible all -m ping` | All hosts | Confirms SSH connectivity, Python 3 availability, and inventory resolution. |
| `ansible-playbook -C site.yml` | All hosts | Runs Ansible in **check mode** (dry run) to preview changes before applying them. |
| `ansible-playbook site.yml` | All hosts | Applies both roles in sequence (`nfs_server` then `nfs_client`). |
| `ansible nfs_server -b -m shell -a "systemctl is-active nfs-server"` | `server-A` | Confirms `nfs-server` daemon is `active`. |
| `ansible nfs_server -b -m shell -a "exportfs -v"` | `server-A` | Displays active kernel NFS exports and resolved export flags. |
| `ansible nfs_server -b -m shell -a "ls -ld /nfs_share"` | `server-A` | Verifies shared directory ownership and permissions (`drwxrwxrwx`). |
| `ansible nfs_client -b -m shell -a "mount \| grep nfs"` | `server-B` | Confirms active NFSv4 mount options (`vers=4.2`, `rw`, `sync`, `hard`). |
| `ansible nfs_client -b -m shell -a "df -h /mnt/nfs_share"` | `server-B` | Verifies mounted capacity and remote `server-A:/nfs_share` source. |
| `ansible nfs_client -b -m shell -a "grep nfs /etc/fstab"` | `server-B` | Confirms persistence across reboots. |
| `ansible nfs_client -b -m shell -a "echo 'NFS Test From Ansible' > /mnt/nfs_share/test.txt"` | `server-B` | Tests client write access across the NFS mount. |
| `ansible nfs_server -b -m shell -a "cat /nfs_share/test.txt"` | `server-A` | Confirms the file written on `server-B` appears immediately on `server-A`. |
