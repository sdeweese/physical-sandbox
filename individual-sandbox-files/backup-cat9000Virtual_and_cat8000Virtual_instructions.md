## 📑 Table of Contents
- [Overview and Sandbox Flavors](#overview-and-sandbox-flavors)
  - [Cisco Catalyst 9000V (Switching Sandbox)](#cisco-catalyst-9000v-switching-sandbox)
  - [Cisco Catalyst 8000V (Routing Sandbox)](#cisco-catalyst-8000v-routing-sandbox)
- [Topology and Access Matrix](#topology-and-access-matrix)
- [Step 0: Pre-Flight Verification and Programmability Prerequisites](#step-0-pre-flight-verification-and-programmability-prerequisites)
  - [A. Log in to Device CLI and Check Version](#a-log-in-to-device-cli-and-check-version)
  - [B. Verify NETCONF and RESTCONF Configuration](#b-verify-netconf-and-restconf-configuration)
  - [C. Enabling NETCONF and RESTCONF (Prerequisites / Fallback Config)](#c-enabling-netconf-and-restconf-prerequisites--fallback-config)
- [Step-by-Step Getting Started (In-Sandbox Execution)](#step-by-step-getting-started-in-sandbox-execution)
  - [Step 1: Access Tools to work with your Sandbox](#step-1-access-the-in-sandbox-terminal-and-python-environment)
  - [Step 2: Declarative Automation with Terraform](#step-2-declarative-automation-with-terraform)
  - [Step 3: Configuration Management with Ansible](#step-4-configuration-management-with-ansible)
  - [Step 4: Query RESTCONF with Cisco Native YANG Models](#step-5-query-restconf-with-cisco-native-yang-models)
- [Recommended DevNet Learning Lab](#recommended-devnet-learning-lab)

---

# Overview and Sandbox Flavors

Welcome to the **Cisco Catalyst Virtual Programmability Sandbox**. This environment provides dedicated virtual Cisco IOS XE instances paired with a pre-configured **Linux Developer Workstation** to develop, test, and validate network automation workflows without requiring local software installation or physical lab hardware.

### Cisco Catalyst 9000V (Switching Sandbox)
* **Target Audience:** Campus network engineers, NetDevOps teams, and switching automation developers.
* **Focus:** Layer 2 / Layer 3 enterprise switching, VLAN orchestration, interface state parsing, and declarative switch provisioning.
* **Target IP:** `198.18.1.10`

### Cisco Catalyst 8000V (Routing Sandbox)
* **Target Audience:** Enterprise routing engineers, SD-WAN practitioners, and cloud edge developers.
* **Focus:** Enterprise IP routing, static route provisioning, loopback orchestration, and WAN edge automation.
* **Target IP:** `198.18.1.20`

---

# Topology and Access Matrix

Each reservable sandbox provides a dedicated pod consisting of an in-sandbox Linux Developer Workstation and your selected virtual Cisco IOS XE device:

```text
┌────────────────────────────────────────────────────────────────────────┐
│                   In-Sandbox Developer Workstation                     │
│  • Web Terminal & Web VS Code: http://198.18.1.100:8080                │
│  • SSH Jump Host: 198.18.1.100 (developer / C1sco12345)                │
│  • Pre-installed: Python, pyATS, Ansible, Terraform, YANG Suite        │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Management Subnet (198.18.1.0/24)
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
       [ Catalyst 9000V Sandbox ]       [ Catalyst 8000V Sandbox ]
          Cisco Catalyst 9000V             Cisco Catalyst 8000V
              198.18.1.10                      198.18.1.20
          (Switching Sandbox)               (Routing Sandbox)
```

> 📌 **Important — Check Your Active Reservation:**  
> The IP addresses (`198.18.1.10`, `198.18.1.20`, `198.18.1.100`) and credentials (`developer` / `C1sco12345`) listed below reflect the standard internal pod defaults. Always verify the **Credentials & Details** panel on your active DevNet Sandbox reservation page for your specific assigned VPN endpoints, dynamic IP mappings, or password assignments.

| Resource / Tool | Access Method | Target Endpoint | Default Credentials |
| :--- | :--- | :--- | :--- |
| **Developer Workstation (Web UI)** | Browser (VS Code / Web Terminal) | `http://198.18.1.100:8080` | `developer` / `C1sco12345` |
| **Developer Workstation (SSH)** | Terminal / SSH | `198.18.1.100:22` | `developer` / `C1sco12345` |
| **Cisco YANG Suite** | Browser Web GUI | `https://198.18.1.100:8443` | `admin` / `C1sco12345` |
| **Catalyst 9000V (Switch)** | SSH / NETCONF / RESTCONF | `198.18.1.10` (Ports: `22`, `830`, `443`) | `developer` / `C1sco12345` |
| **Catalyst 8000V (Router)** | SSH / NETCONF / RESTCONF | `198.18.1.20` (Ports: `22`, `830`, `443`) | `developer` / `C1sco12345` |

---

# Step 0: Pre-Flight Verification and Programmability Prerequisites

Before running automation scripts or API calls, start with familiar CLI commands to verify that your virtual device is online, running the expected software version, and has the required programmatic services enabled.

### A. Log in to Device CLI and Check Version
From the Developer Workstation terminal, SSH into your target device:

If using the C9000V Sandbox (Switch):
```bash
ssh developer@198.18.1.10
# Enter password: C1sco12345
```

If using the C8000V Sandbox (Router):
```bash
ssh developer@198.18.1.20
# Enter password: C1sco12345
```

Once logged in, verify the software release and platform:
```bash
show version | include Software|processor
# You should receive output similar to: Cisco IOS XE Software, Version 26.2.01
# cisco C9000V (or C8000V) (virtual) processor with 3816432K/3072K bytes of memory.
```

---

### B. Verify NETCONF and RESTCONF Configuration
Check the running configuration to confirm programmatic services are active:

```bash
show running-config | section netconf
# You should receive output: 
# netconf-yang

show running-config | section restconf|http
# You should receive output:
# ip http server
# ip http secure-server
# restconf

show netconf-yang status
# You should receive output: 
# netconf-yang: enabled
```

---

### C. Enabling NETCONF and RESTCONF (Prerequisites / Fallback Config)
If NETCONF or RESTCONF are not present (or if the configuration was wiped), apply the following prerequisite configuration directly at the CLI prompt:

```bash
configure terminal
!
! Enable AAA and local privilege level 15 user
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username developer privilege 15 secret C1sco12345
!
! Enable HTTPS Server and RESTCONF API
ip http server
ip http secure-server
restconf
!
! Enable Model-Driven NETCONF over SSH (Port 830)
netconf-yang
!
end
write memory
```

Type `exit` to return to the Developer Workstation terminal.

---

# Step-by-Step Getting Started (In-Sandbox Execution)

All required runtimes, CLI binaries, Python virtual environments, and sample script repositories are **pre-configured on the Developer Workstation (`198.18.1.100`)**.

---

### Step 1: Access Tools to work with your Sandbox

Using your machine's terminal window, you can interface directly with your sandbox. Note, for the tools below, you may need to review the linked documents to download or install the tool to your device.

---

### Step 2: Declarative Automation with Terraform

#### 💡 What is Terraform?
[Terraform](https://developer.hashicorp.com/terraform/intro) is an open-source **Infrastructure as Code (IaC)** tool created by HashiCorp. It allows you to define, provision, and manage network infrastructure using human-readable, declarative configuration files (`.tf`). 

In this sandbox, we use the official **[Cisco IOS XE Terraform Provider (`CiscoDevNet/iosxe`)](https://registry.terraform.io/providers/CiscoDevNet/iosxe/latest)**, which translates Terraform resources into native Cisco IOS XE RESTCONF transactions.

1. Navigate to the Terraform workspace:
   ```bash
   mkdir -p ~/samples/terraform && cd ~/samples/terraform
   ```

2. Create the `main.tf` configuration (select your target IP: `198.18.1.10` for C9000V or `198.18.1.20` for C8000V):
   ```bash
   cat <<'EOF' > main.tf
   terraform {
     required_providers {
       iosxe = {
         source  = "CiscoDevNet/iosxe"
         version = ">= 0.5.0"
       }
     }
   }

   provider "iosxe" {
     # Target: 198.18.1.10 (C9000V) or 198.18.1.20 (C8000V)
     host     = "198.18.1.10"
     username = "developer"
     password = "C1sco12345"
   }

   resource "iosxe_interface_loopback" "loopback100" {
     name        = "100"
     description = "Provisioned via Terraform in DevNet Virtual Sandbox"
     ip_address  = "10.100.100.1"
     subnet_mask = "255.255.255.255"
   }
   EOF
   ```

3. Initialize the provider, inspect the execution plan, and apply the configuration:
   ```bash
   terraform init
   terraform plan
   terraform apply -auto-approve
   ```

---

### Step 3: Configuration Management with Ansible

#### 💡 What is Ansible?
[Ansible](https://www.ansible.com/overview/how-ansible-works) is an open-source, agentless automation engine used for configuration management and orchestration. In this sandbox, we use the official **[Ansible `cisco.ios` Collection](https://galaxy.ansible.com/ui/repo/published/cisco/ios/)**, which provides declarative modules (`ios_vlans`, `ios_static_routes`, `ios_interfaces`) to manage Cisco IOS XE network devices over SSH.

1. Navigate to the Ansible workspace:
   ```bash
   mkdir -p ~/samples/ansible && cd ~/samples/ansible
   ```

2. Create the inventory file:
   ```bash
   cat <<'EOF' > inventory.yaml
   all:
     hosts:
       target_device:
         # Target: 198.18.1.10 (C9000V) or 198.18.1.20 (C8000V)
         ansible_host: 198.18.1.10
         ansible_user: developer
         ansible_password: C1sco12345
         ansible_network_os: cisco.ios.ios
         ansible_connection: network_cli
   EOF
   ```

3. Create the playbook:
   * **For C9000V (Switching - VLAN Provisioning):**
     ```bash
     cat <<'EOF' > configure_device.yaml
     - name: Manage Catalyst VLANs
       hosts: target_device
       gather_facts: no
       tasks:
         - name: Create VLAN 100
           cisco.ios.ios_vlans:
             config:
               - vlan_id: 100
                 name: DevNet_Automated_VLAN
             state: merged
     EOF
     ```
   * **For C8000V (Routing - Static Route Provisioning):**
     ```bash
     cat <<'EOF' > configure_device.yaml
     - name: Manage Catalyst Routing
       hosts: target_device
       gather_facts: no
       tasks:
         - name: Configure Static Route
           cisco.ios.ios_static_routes:
             config:
               - address_families:
                   - afi: ipv4
                     routes:
                       - dest: 10.50.0.0/16
                         next_hops:
                           - forward_router_address: 198.18.1.1
             state: merged
     EOF
     ```

4. Run the playbook:
   ```bash
   ansible-playbook -i inventory.yaml configure_device.yaml
   ```

---

### Step 4: Query RESTCONF with Cisco Native YANG Models

#### 💡 What is RESTCONF & Python Requests?
[RESTCONF (RFC 8040)](https://datatracker.ietf.org/doc/html/rfc8040) is an HTTP-based protocol that provides a programmatic interface for accessing data defined in YANG models using standard JSON or XML payloads. Using the popular [Python Requests Library](https://requests.readthedocs.io/), developers can perform RESTful `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` requests directly against Cisco devices.

Run these Python one-liners directly from the Developer Workstation to query **Cisco Native YANG models**:

```bash
# 1. Query Device Hostname (Cisco-IOS-XE-native Config Model)
python3 -c "import requests; print(requests.get('https://198.18.1.10/restconf/data/Cisco-IOS-XE-native:native/hostname', auth=('developer','C1sco12345'), headers={'Accept':'application/yang-data+json'}, verify=False).json())"

# 2. Query Interface Operational Statistics (Cisco-IOS-XE-interfaces-oper Model)
python3 -c "import requests; print(requests.get('https://198.18.1.10/restconf/data/Cisco-IOS-XE-interfaces-oper:interfaces/interface=GigabitEthernet1', auth=('developer','C1sco12345'), headers={'Accept':'application/yang-data+json'}, verify=False).json())"

# 3. Query Device Memory Statistics (Cisco-IOS-XE-memory-oper Model)
python3 -c "import requests; print(requests.get('https://198.18.1.10/restconf/data/Cisco-IOS-XE-memory-oper:memory-statistics', auth=('developer','C1sco12345'), headers={'Accept':'application/yang-data+json'}, verify=False).json())"
```
*(Note: Replace `198.18.1.10` with `198.18.1.20` when querying C8000V).*

---

# Recommended DevNet Learning Lab

Follow this official guided learning lab to explore and validate Cisco YANG data models with hands-on exercises:

* **[Cisco YANG Suite: Introduction & Launching](https://developer.cisco.com/learning/labs/intro-yangsuite/introduction-launching-yang-suite/):** Master GUI-based YANG model exploration, device profiling, and RPC building using Cisco YANG Suite.
* **[RESTCONF: Cisco IOS XE YANG Documentation Hub](https://ciscodevnet.github.io/cisco-ios-xe-openapi-swagger/index.html/):** Learn how to use RESTCONF with YANG models for device configuration and data retrieval.
