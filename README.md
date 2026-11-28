# Workstation

[![Ubuntu 26.04](https://img.shields.io/badge/Ubuntu-26.04%20LTS-E95420?style=flat&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Ubuntu 24.04](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?style=flat&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Ubuntu 22.04](https://img.shields.io/badge/Ubuntu-22.04%20LTS-E95420?style=flat&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Slurm](https://img.shields.io/badge/Slurm-Client-00599C?style=flat)](https://slurm.schedmd.com/)
[![Singularity](https://img.shields.io/badge/Container-SingularityCE-1E88E5?style=flat)](https://sylabs.io/singularity/)
[![Docker](https://img.shields.io/badge/Container-Docker%20CE-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)

This directory contains modular scripts and an orchestrating **Makefile** for **installing, updating, or reconfiguring active workstations** (physical PCs or VMs) at LPS/UFRJ running **Ubuntu 22.04, 24.04, and 26.04**.

Unlike legacy versions, all scripts have been modernized for:
* Non-interactive execution (zero blue debconf dialogs for Kerberos and LDAP);
* Modern Netplan standard syntax (`routes: - to: default, via: ...`);
* Official Sylabs SingularityCE installation with automated fakeroot for LDAP domain users;
* Resilient NFS mounts with boot hang protection (`_netdev,nofail`).

---

## 📁 Repository Structure

```text
workstation/
├── Makefile                        # Main automation targets with interactive prompts
├── README.md                       # Documentation and comprehensive installation guide
├── config.env                      # Local node configuration variables
├── .gitignore                      # Git ignored patterns
├── scripts/
│   ├── 01_setup_network.sh         # Static Netplan, hostname & passwordless sudo
│   ├── 02_install_base.sh          # Sysctl, NFS shares, silent Kerberos/LDAP & SSHD
│   ├── 03_install_docker.sh        # Docker CE, log rotation & reboot cleanup service
│   ├── 04_install_singularity.sh   # Sylabs SingularityCE & domain user fakeroot setup
│   ├── 05_custom_login_screen.sh   # GDM login screen customization (hide user list)
│   ├── 06_install_cuda.sh          # NVIDIA drivers & CUDA Toolkit (optional if GPU)
│   ├── 07_configure_docker_gpu_toolkit.sh # NVIDIA Container Toolkit for Docker
│   ├── 08_install_slurm_client.sh  # SLURM client tools, munge key & sjstat
│   └── 09_install_dev_tools.sh     # Dev tools (VS Code & Google Antigravity CLI/App)
├── files/
│   ├── 00-main-message             # Login welcome MOTD banner
│   ├── 60-lps-sshd.conf            # SSH server drop-in (/etc/ssh/sshd_config.d/)
│   ├── timesyncd.conf              # NTP configuration
│   ├── krb5.conf                   # Kerberos client template
│   ├── nslcd.conf                  # LDAP client template
│   └── login-logger.sh             # PAM session audit logger script
└── tests/
    └── test_in_docker.sh           # Automated Docker validation suite in Ubuntu 26
```

---

## 🛠️ Makefile Commands

You can run the entire process sequentially or execute specific stages individually:

```bash
# Display all available targets and options
make help

# Run all configuration steps from start to finish (prompts for hostname/IP with config.env defaults)
sudo make install

# Or run a specific step:
sudo make network           # [Step 1] Configure static Netplan, hostname, and NOPASSWD sudo
sudo make base              # [Step 2] Install base packages, NFS mounts, Kerberos & LDAP
sudo make docker            # [Step 3] Install Docker CE, configure log rotation & cleanup
sudo make singularity       # [Step 4] Install SingularityCE & configure LDAP fakeroot
sudo make gdm               # [Step 5] Customize GDM login screen & wallpaper
sudo make cuda              # [Step 6] Install NVIDIA Drivers & CUDA Toolkit (optional)
sudo make gpu-toolkit       # [Step 7] Configure NVIDIA Container Toolkit for Docker (optional)
sudo make slurm-client      # [Step 8] Configure SLURM client & munge for cluster job submission
sudo make dev-tools         # [Step 9] Install developer tools (VS Code & Antigravity)

# Utilities:
sudo make motd              # Re-apply MOTD welcome message
sudo make fakeroot          # Re-sync fakeroot permissions for LDAP users in Singularity
sudo make cleanup           # Re-run Docker cleanup configuration
sudo make reboot            # Reboot the machine to apply kernel and service updates

# 🧪 Docker Validation (Ubuntu 26 amd64 container simulation)
make test-all               # Run automated validation matrix across all steps
make test-step STEP=08      # Test a specific step (e.g. SLURM client)
make test-shell             # Open interactive bash shell inside Ubuntu 26 container
```

---

## ⚙️ Local Configuration (`config.env`)

The [`config.env`](config.env) file sets default parameters for the local node:

```bash
NODE_HOSTNAME="bancada01"
NODE_IP="146.164.147.201"
NETMASK="24"
GATEWAY="146.164.147.1"
DOMAIN="lps.ufrj.br"
ADMIN_USER="cluster"
SINGULARITY_VERSION="4.6.0"
```

> **Tip:** When running `sudo make install` or `sudo make network`, you will be prompted for hostname and IP with these defaults pre-filled (press <kbd>Enter</kbd> to accept).

---

## 📋 Script Catalog

| Script / Makefile Target | Description |
| :--- | :--- |
| `make install` | Master orchestrator. Prompts for node info and runs all steps (1 through 9) in sequence, handling GPU detection. |
| `make network` / [`scripts/01_setup_network.sh`](scripts/01_setup_network.sh) | Detects the active physical interface (e.g., `eno1`), generates `/etc/netplan/01-netcfg.yaml`, sets hostname, and configures sudo NOPASSWD for `cluster`. |
| `make base` / [`scripts/02_install_base.sh`](scripts/02_install_base.sh) | Sets kernel panic constraints (`panic_on_oom`), mounts NFS shares (`/mnt/market_place`, `/mnt/shared/...`, `/home`), preseeds debconf, and installs Kerberos/LDAP silently, activating `pam_mkhomedir` and SSH drop-in. |
| `make docker` / [`scripts/03_install_docker.sh`](scripts/03_install_docker.sh) | Adds official Docker Inc. repository, installs Docker CE, configures daemon log rotation (`50m`), adds user to group, and installs reboot cleanup service. |
| `make singularity` / [`scripts/04_install_singularity.sh`](scripts/04_install_singularity.sh) | Installs official Sylabs SingularityCE (version from `config.env`) via `.deb` package and configures fakeroot permissions for LDAP users. |
| `make gdm` / [`scripts/05_custom_login_screen.sh`](scripts/05_custom_login_screen.sh) | Hides the user list on the GDM login screen via dconf database (`disable-user-list=true`) and applies LPS custom wallpaper. |
| `make cuda` / [`scripts/06_install_cuda.sh`](scripts/06_install_cuda.sh) | *(Optional if GPU)* Checks for NVIDIA GPU via `lspci`, adds `cuda-keyring`, installs driver and toolkit, and sets up `/etc/profile.d/cuda.sh`. |
| `make gpu-toolkit` / [`scripts/07_configure_docker_gpu_toolkit.sh`](scripts/07_configure_docker_gpu_toolkit.sh) | *(Optional if GPU)* Installs NVIDIA Container Toolkit runtime and configures Docker for `--gpus all` acceleration. |
| `make slurm-client` / [`scripts/08_install_slurm_client.sh`](scripts/08_install_slurm_client.sh) | Configures the workstation as a SLURM cluster submitter node (syncs `munge.key`, installs SLURM client tools & `sjstat`, without running `slurmd`). |
| `make dev-tools` / [`scripts/09_install_dev_tools.sh`](scripts/09_install_dev_tools.sh) | Installs Visual Studio Code (via official Microsoft APT repository) and Google Antigravity (CLI `agy` + desktop application). |
| `make motd` | *(Utility)* Updates or reinstalls the workstation welcome banner (MOTD) in `/etc/update-motd.d/00-main-message`. |
| `make fakeroot` | *(Utility)* Re-syncs fakeroot permissions for domain users in Singularity without reinstalling. |
| `make cleanup` | *(Alias)* Re-runs Docker configuration and cleanup service registration. |

---

## 📖 Manual Step-by-Step Installation Guide

For administrators who wish to understand each component in depth or perform the installation manually without the Makefile orchestrator, this section explains each step, the tools involved, their purpose, and their exact configuration.

---

### Step 1: Network, Hostname & Administrative Privileges

**Objective:** Configure deterministic static network identity using modern Netplan syntax and ensure passwordless administrative escalation for the local manager.

1. **Physical Interface Auto-Detection:**  
   Identifies the active Ethernet network adapter (ignoring loopback, virtual, and wireless devices):
   ```bash
   IFACE=$(ip -o link show | awk -F': ' '$2 !~ "^(lo|docker|veth|br-|vir|wl)" {print $2; exit}')
   ```

2. **Hostname & Local Name Resolution (`/etc/hosts`):**  
   Sets the workstation hostname (e.g. `bancada01`) and registers it in `/etc/hosts`:
   ```bash
   hostnamectl set-hostname bancada01
   echo -e "146.164.147.201\tbancada01.lps.ufrj.br\tbancada01" >> /etc/hosts
   ```

3. **Modern Netplan Configuration (`/etc/netplan/01-netcfg.yaml`):**  
   Employs modern routing syntax (`routes: - to: default, via: ...` avoiding deprecated `gateway4`):
   ```yaml
   network:
     version: 2
     renderer: networkd
     ethernets:
       eno1:
         dhcp4: false
         addresses:
           - 146.164.147.201/24
         routes:
           - to: default
             via: 146.164.147.1
         nameservers:
           addresses: [146.164.147.2, 8.8.8.8, 8.8.4.4]
           search: [lps.ufrj.br]
   ```
   Apply configuration:
   ```bash
   netplan apply
   ```

4. **Sudoers NOPASSWD for `cluster`:**  
   Enables seamless automation and maintenance:
   ```bash
   echo "cluster ALL=(ALL:ALL) NOPASSWD: ALL" > /etc/sudoers.d/cluster
   chmod 0440 /etc/sudoers.d/cluster
   ```

---

### Step 2: System Hardening, NFS Shares & Centralized Authentication

**Objective:** Prevent kernel freezes, mount central laboratory storage safely, and enable seamless domain logins via Kerberos (KDC) and LDAP (NSS).

1. **Kernel OOM Constraints (`/etc/sysctl.conf`):**  
   If the machine runs out of memory, force an orderly reboot after 10 seconds instead of locking up the system:
   ```bash
   vm.panic_on_oom=1
   kernel.panic=10
   ```

2. **Resilient NFS Storage Mounts (`/etc/fstab`):**  
   Mounts shared data, tools, and user home folders with boot-protection flags:
   - `_netdev`: Waits until network interfaces are fully active before mounting.
   - `nofail`: Prevents boot aborts if storage nodes are rebooting or offline.
   - `rsize=32768,wsize=32768,bg,intr`: High throughput and interruptible I/O.
   ```text
   10.1.1.202:/volume1/homes /home nfs _netdev,nofail,rsize=32768,wsize=32768,bg,intr,sync 0 0
   10.1.1.202:/volume1/market_place /mnt/market_place nfs _netdev,nofail,rsize=32768,wsize=32768,bg,intr,sync 0 0
   10.1.1.204:/shares/projects /mnt/shared/storage03/projects nfs _netdev,nofail,rsize=32768,wsize=32768,bg,intr,sync 0 0
   ```

3. **Silent Debconf Preseeding:**  
   Pre-configures package questions to eliminate interactive prompts during script runs:
   ```bash
   cat <<EOF | debconf-set-selections
   krb5-config krb5-config/default_realm string LPS.UFRJ.BR
   krb5-config krb5-config/kerberos_servers string auth-server.lps.ufrj.br
   krb5-config krb5-config/admin_server string auth-server.lps.ufrj.br
   nslcd nslcd/ldap-uris string ldap://auth-server.lps.ufrj.br
   nslcd nslcd/ldap-base string dc=lps,dc=ufrj,dc=br
   libpam-runtime libpam-runtime/profiles multiselect unix, krb5, ldap, mkhomedir
   EOF
   ```

4. **Kerberos & LDAP NSS Packages:**  
   Installs `krb5-user`, `libpam-krb5`, `libnss-ldapd`, and `nslcd`. Deploys `/etc/krb5.conf` and `/etc/nslcd.conf`.

5. **Automatic Home Creation via PAM:**  
   Initializes user skeleton files on first login:
   ```text
   # In /etc/pam.d/common-session
   session required pam_mkhomedir.so skel=/etc/skel/ umask=022
   ```

---

### Step 3: Docker Community Edition (CE) & Cleanup Automation

**Objective:** Install the official upstream Docker engine, configure log rotation to prevent disk exhaustion, and register an automated systemd reboot cleanup service.

1. **Official Upstream Docker Repository:**  
   Downloads official Docker GPG key to `/etc/apt/keyrings/docker.asc` and registers `https://download.docker.com/linux/ubuntu`.
2. **Daemon Log Rotation (`/etc/docker/daemon.json`):**  
   Restricts container stdout/stderr log growth to 50MB with 3 rotations:
   ```json
   {
     "log-driver": "json-file",
     "log-opts": {
       "max-size": "50m",
       "max-file": "3"
     }
   }
   ```
3. **Reboot Cleanup Service (`docker-reboot-clean.service`):**  
   Prunes stopped containers, dangling networks, and dangling images upon node boot:
   ```bash
   docker system prune -f
   ```

---

### Step 4: Sylabs SingularityCE & Automated LDAP Fakeroot

**Objective:** Provide secure, unprivileged container runtime support for HPC workloads with automated subuid/subgid mapping for LDAP domain users.

1. **Install Sylabs SingularityCE Package:**  
   Downloads and installs official Sylabs SingularityCE `.deb` package (version defined in `config.env`, e.g., `4.6.0`).
2. **LDAP User Fakeroot Synchronization:**  
   Queries `getent passwd` for UID $\ge 1000$ and maps 65,536 subordinate UIDs and GIDs in `/etc/subuid` and `/etc/subgid`, running:
   ```bash
   singularity config fakeroot --add <username>
   ```

---

### Step 5: Desktop Login Screen Customization (GDM)

**Objective:** Configure GNOME Display Manager (GDM) for a clean laboratory workstation experience.

1. **Disable User List:**  
   In a multi-user LDAP domain with hundreds of accounts, displaying user avatars causes UI freezes. Deploys dconf profile to set:
   ```ini
   [org/gnome/login-screen]
   disable-user-list=true
   ```
2. **Custom Laboratory Wallpaper:**  
   Applies official LPS high-resolution branding to the GDM background.

---

### Steps 6 & 7: NVIDIA GPU Drivers, CUDA & Container Toolkit (Optional)

**Objective:** Accelerate deep learning and scientific computing workloads on machines equipped with NVIDIA GPUs.

1. **GPU Detection:**  
   Checks `lspci | grep -Ei 'VGA.*NVIDIA|3D.*NVIDIA'` before installing GPU stacks.
2. **NVIDIA Driver & CUDA Toolkit:**  
   Installs `cuda-keyring`, proprietary driver, and CUDA SDK. Sets persistent environment in `/etc/profile.d/cuda.sh`.
3. **NVIDIA Container Toolkit:**  
   Configures Docker runtime engine (`nvidia-ctk runtime configure --runtime=docker`) enabling `--gpus all` execution.

---

### Step 8: SLURM Workload Manager Client & Munge

**Objective:** Allow laboratory workstation users to submit batch jobs (`sbatch`) and monitor queues (`sinfo`, `squeue`, `sjstat`) on the Caloba HPC cluster.

1. **Munge Key Synchronization:**  
   Copies shared key from `/mnt/market_place/slurm_build/munge.key` (permissions `0400`, owner `munge:munge`) and enables `munge`.
2. **SLURM Client Tools:**  
   Installs `slurm-client`, links `/mnt/market_place/slurm_build/slurm.conf` to `/etc/slurm/slurm.conf`, and installs `/usr/bin/sjstat`.

---

### Step 9: Developer Tools (VS Code & Antigravity)

**Objective:** Equip workstations with official productivity and AI coding environments.

1. **Visual Studio Code:**  
   Configures official Microsoft APT repository (`packages.microsoft.com`) and installs `code`.
2. **Google Antigravity:**  
   Installs the Google Antigravity CLI tool (`agy`) and desktop application environment for laboratory research and development.
