# 🔷 Domain 1: Cloud Concepts & Architecture
### *~23% of Exam • High-Yield Foundation*

> 💡 **Mnemonic**: **C.L.O.U.D.** → Concepts, Layers, Ownership, Use cases, DR  
> 📝 **Back to**: [[Home]]

---

## 🎯 In 10 Seconds
- **Service Models**: IaaS (You control OS+) vs PaaS (You control Apps) vs SaaS (You control Data)
- **NIST 5 Essentials**: On-demand, Broad access, Pooling, Elasticity, Measured
- **Shared Responsibility**: Provider secures *of* the cloud; You secure *in* the cloud
- **DR Metrics**: RTO = Time to recover | RPO = Data loss allowed

---

## 🏗️ Service Models: Who Manages What?

| Model | You Manage | CSP Manages | Best Use Case |
|-------|------------|-------------|---------------|
| **On-Prem** | EVERYTHING | Nothing | Legacy compliance |
| **IaaS** | OS + Apps + Data + Security | Physical → Hypervisor | Lift & shift legacy apps |
| **PaaS** | Apps + Data | Physical → Runtime | Devs focus on code |
| **SaaS** | Data + Config ONLY | Everything | Email, CRM, Office apps |
| **FaaS** | Code ONLY | Everything + Runtime | Event-driven microservices |

💡 *"I Provide Services"* = IaaS → PaaS → SaaS

---

## 🌥️ NIST 5 Essentials (MEMORIZE)

| Characteristic | Simple Definition | Exam Keyword |
|----------------|-------------------|--------------|
| **On-demand self-service** | Get it yourself, no human interaction | "Automated provisioning" |
| **Broad network access** | Access from anywhere, any device | "Mobile, web, heterogeneous" |
| **Resource pooling** | Multi-tenant, shared hardware | "Location independence" |
| **Rapid elasticity** | Scale up/down automatically | "Dynamic, auto-scale" |
| **Measured service** | Pay-per-use, metered billing | "Usage tracking, pay-as-you-go" |

🧠 **Memory Hook**: *"O.B.R.R.M." = Oh Boy, Rob Runs Machines*

---

## 🤝 Shared Responsibility Matrix

| Responsibility | IaaS | PaaS | SaaS |
|:---------------|:----:|:----:|:----:|
| Physical Security | CSP | CSP | CSP |
| Network & Hypervisor | CSP | CSP | CSP |
| Guest OS & Middleware | **YOU** | CSP | CSP |
| Applications | **YOU** | **YOU** | CSP |
| Data & IAM | **YOU** | **YOU** | **YOU** |

> 💡 **Rule**: As you go UP the stack, YOU manage LESS.  
> ⚠️ **Exam Trap**: "Cloud = secure by default" → FALSE! You ALWAYS have responsibilities.

---

## 🏢 Deployment Models

| Model | Description | Best For |
|-------|-------------|----------|
| **Public** | Shared, multi-tenant, internet | Startups, scalable web apps |
| **Private** | Dedicated, single-tenant | Gov, healthcare, strict compliance |
| **Hybrid** | Mix of public + private | Enterprise burst capacity, data sovereignty |
| **Community** | Shared by orgs with common goals | Banks, hospitals, research groups |

---

## 🆘 DR Metrics (CRITICAL!)

| Metric | Measures | Simple Question | Target |
|--------|----------|-----------------|--------|
| **RTO** (Recovery Time) | TIME | "How fast must we be back online?" | Lower = better |
| **RPO** (Recovery Point) | DATA | "How much data can we lose?" | Lower = better |
| **MTTR** | AVG TIME | "Average repair time?" | Track & improve |
| **MTBF** | RELIABILITY | "Time between failures?" | Higher = better |

🧠 **Memory Hook**: *RTO = Time | RPO = Data*

---

## 🚨 Top 5 Exam Traps
1. ⚠️ "Provider patches hypervisor" → ✅ **TRUE** (Always CSP)
2. ⚠️ "Legacy app migration" → ✅ **IaaS** or Hybrid
3. ⚠️ "SaaS = no security" → ✅ **FALSE** (You still manage data & access)
4. ⚠️ "RTO & RPO are the same" → ✅ **FALSE** (Time vs Data)
5. ⚠️ "SLA = security controls" → ✅ **FALSE** (SLA = uptime/performance)