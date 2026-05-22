### *~17% of Exam • Controls & Virtualization*

> 💡 **Mnemonic**: **P.L.A.N.** → Protect, Lock, Architect, Nurture  
> 📝 **Back to**: [[Home]]

---

## 🎯 In 10 Seconds
- **Virtualization**: Hypervisor hardening is #1 priority. VM Escape = biggest threat.
- **Network**: Security Groups = Stateful/Instance | NACLs = Stateless/Subnet
- **Management Plane**: MFA + Logging + Bastion hosts = NON-NEGOTIABLE
- **Containers**: Share OS kernel = less isolation than VMs

---

## 🖥️ Virtualization Security

### Hypervisor Types
| Type | Name | Where it Runs | Examples |
|------|------|---------------|----------|
| **Type 1** | Bare-metal | Directly on hardware | ESXi, Hyper-V, KVM |
| **Type 2** | Hosted | On top of guest OS | VMware Workstation, VirtualBox |

### Key Threat: VM Escape
> ⚠️ Attacker breaks out of guest VM → compromises hypervisor → controls ALL VMs on host.
> **Prevention**: Patch hypervisor, disable unnecessary features, strict isolation.

---

## 🌐 Cloud Network Security

| Component | Layer | Key Feature |
|-----------|-------|-------------|
| **VPC/VNET** | Logical | Your private cloud network |
| **Security Group** | Instance | Stateful firewall (Allow rules ONLY) |
| **NACL** | Subnet | Stateless firewall (Allow + Deny rules) |
| **WAF** | Layer 7 | Protects web apps (SQLi, XSS) |
| **Load Balancer** | Layer 4/7 | Distributes traffic, DDoS mitigation |

🧠 **Memory Hook**: *SG = Stateful/Instance | NACL = Stateless/Subnet*

---

## 🔐 Management Plane vs Data Plane

| Plane | What It Is | Security Focus |
|-------|------------|----------------|
| **Management** | APIs, Console, CLI, SSH/RDP | 🔐 MFA, IP Whitelisting, Logging (CloudTrail), PAM |
| **Data** | Actual app traffic, DB queries, file transfers | 🛡️ Encryption (TLS), DLP, WAF, Firewalls |

> ⚠️ **Exam Trap**: Compromising Management Plane = Full Account Takeover.

---

## 📦 Containers vs VMs

| Feature | Virtual Machine (VM) | Container |
|---------|----------------------|-----------|
| **Isolation** | Strong (Full OS per VM) | Light (Shares Host OS Kernel) |
| **Boot Time** | Slow (Minutes) | Fast (Seconds) |
| **Overhead** | High | Low |
| **Security Risk** | VM Escape (Hypervisor) | Container breakout (Kernel exploit) |

### Container Best Practices
- ✅ Scan images before deploy (Trivy, Snyk)
- ✅ Run as non-root
- ✅ Use secrets manager (NOT env vars)
- ✅ Limit capabilities & network policies

---

## 🚨 Top 5 Exam Traps
1. ⚠️ "Type 2 hypervisor for production" → ✅ **FALSE** (Use Type 1)
2. ⚠️ "Security Groups block by default" → ✅ **TRUE** (Deny all inbound by default)
3. ⚠️ "Containers = VMs" → ✅ **FALSE** (Containers share kernel)
4. ⚠️ "Management plane = low risk" → ✅ **FALSE** (Highest risk target)
5. ⚠️ "WAF replaces firewall" → ✅ **FALSE** (WAF = App layer, Firewall = Network layer)