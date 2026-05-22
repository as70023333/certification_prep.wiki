# 🔷 DOMAIN 1 CHEAT SHEET: Cloud Concepts & Architecture
### *~23% of Exam • Quick Reference Guide*

> 💡 **Mnemonic**: **C.L.O.U.D.** → Concepts, Layers, Ownership, Use cases, DR  
> 🔗 **Back to**: [Main Nav](Home) • [Domain 1 Full](Domain-1-Study-Guide)

---

## 🎯 Top 5 Must-Know Concepts

| # | Concept | Key Point | Exam Frequency |
|---|---------|-----------|----------------|
| 1 | **Shared Responsibility** | Provider ≠ You; varies by model | ⭐⭐⭐⭐⭐ EVERYWHERE |
| 2 | **Service Models** | IaaS vs PaaS vs SaaS control levels | ⭐⭐⭐⭐⭐ High |
| 3 | **NIST 5 Essentials** | On-demand, Broad access, Pooling, Elasticity, Measured | ⭐⭐⭐⭐ High |
| 4 | **Deployment Models** | Public/Private/Hybrid/Community use cases | ⭐⭐⭐ Medium |
| 5 | **Design Principles** | Scalability, Elasticity, Resilience, Portability | ⭐⭐⭐ Medium |

---

## 🏗️ Service Models: Who Manages What?

| MODEL | YOU MANAGE | CSP MANAGES |
|:------|:-----------|:------------|
| **On-Prem** | EVERYTHING | Nothing |
| **IaaS** | OS + Apps + Data + Security | Physical → Hypervisor |
| **PaaS** | Apps + Data | Physical → Runtime |
| **SaaS** | Data + Config ONLY | Everything |
| **FaaS** | Code ONLY | Everything + Runtime |

💡 **Mnemonic**: *"I Provide Services"* = IaaS → PaaS → SaaS


**Quick Decision Tree**:
- Legacy app, minimal changes? → **IaaS**
- Dev team wants to focus on code? → **PaaS**  
- End-user app (email, CRM)? → **SaaS**
- Event-driven, microservices? → **FaaS/Serverless**

---

## 🌥️ NIST 5 Essentials (MEMORIZE!)

| # | Characteristic | Simple Definition | Example |
|---|----------------|-------------------|---------|
| 1 | **On-demand self-service** | Get it yourself, no human interaction | AWS Console spin-up |
| 2 | **Broad network access** | Access from anywhere, any device | Mobile app, web browser |
| 3 | **Resource pooling** | Multi-tenant, shared infrastructure | AWS serves thousands |
| 4 | **Rapid elasticity** | Scale up/down automatically | Auto-scaling group |
| 5 | **Measured service** | Pay-per-use, metered billing | $/hour, $/GB |

🧠 **Mnemonic**: **"O.B.R.R.M"** = "**O**h **B**oy, **R**ob **R**uns **M**achines"

---

## 🤝 Shared Responsibility Model

### Visual Matrix:



⚠️ **#1 Exam Trap**: "Cloud is secure by default" → **FALSE!** You ALWAYS have responsibilities.

---

## 🏢 Deployment Models

| Model | Description | Best For | Cost | Control |
|-------|-------------|----------|------|---------|
| **Public** | Shared infrastructure, internet | Startups, web apps | $ Lowest | 🔒 Lowest |
| **Private** | Dedicated, single tenant | Gov, healthcare, compliance | $$$$ Highest | 🔒 Highest |
| **Hybrid** | Mix of public + private | Enterprise, burst capacity | $$ Medium | 🔒 High |
| **Community** | Shared by orgs with common goals | Banks, hospitals sharing | $$$ High-Med | 🔒 Medium |

 **Memory Hook**: **H**ybrid = **H**as both ☁️ + 🏢

---

## 🎨 Design Principles

| Principle | What It Means | Exam Keyword |
|-----------|---------------|--------------|
| **Scalability** | Handle growth (add resources) | "Growing demand" |
| **Elasticity** | Auto scale up/down | "Automatic", "dynamic" |
| **Resilience** | Bounce back from failure | "Recover", "fault tolerant" |
| **Fault Tolerance** | No downtime if component fails | "No single point of failure" |
| **Portability** | Move between providers | "Migrate", "vendor independence" |
| **Interoperability** | Systems work together | "Integrate", "exchange data" |
| **Reversibility** | Exit & delete everything | "Leave provider", "exit strategy" |

🧠 **Mnemonic**: **"I.P.R.R."** = "**I** **P**refer **R**eliable **R**ainbows"

---

## 🆘 DR Metrics (CRITICAL!)

| Metric | Measures | Question It Answers | Target |
|--------|----------|---------------------|--------|
| **RTO** (Recovery Time Objective) | **TIME** | "How fast must we recover?" | Lower = better |
| **RPO** (Recovery Point Objective) | **DATA** | "How much data can we lose?" | Lower = better |
| **MTTR** (Mean Time to Repair) | **AVG TIME** | "How long to fix on average?" | Track & improve |
| **MTBF** (Mean Time Between Failures) | **RELIABILITY** | "How often does it fail?" | Higher = better |

🧠 **Memory Hook**: **RTO = Time** | **RPO = Data** ("Point" in time you recover to)

---

## ⚡ Quick Reference: Common Exam Scenarios

| Scenario | Answer | Why |
|----------|--------|-----|
| "Legacy app, minimal changes" | **IaaS** | Need OS control |
| "Dev team wants to code, not manage infra" | **PaaS** | Focus on apps |
| "Email/CRM for employees" | **SaaS** | Ready-to-use app |
| "Data must stay in country" | **Private/Hybrid** | Sovereignty |
| "Handle traffic spikes" | **Elasticity** | Auto-scale |
| "Avoid vendor lock-in" | **Portability** | Move between providers |
| "Most control" | **IaaS** (or On-Prem) | You manage most |
| "Least management" | **SaaS** | CSP manages everything |
| "Who patches hypervisor?" | **CSP** | Always provider |
| "Who patches guest OS in IaaS?" | **YOU** | Customer responsibility |

---

## 📚 Key NIST Documents

| Document | Title | What It Covers |
|----------|-------|----------------|
| **SP 800-145** | NIST Definition of Cloud Computing | 5 essentials, 3 models, 4 deployments |
| **SP 800-144** | Guidelines on Security for Public Clouds | Security considerations |
| **SP 800-53** | Security & Privacy Controls | Control catalog |
| **SP 800-37** | Risk Management Framework | RMF process |

🧠 **Memory Hook**: **145** = "**1-4-5** essentials"

---

## 🚨 Top 10 Exam Traps

1. ⚠️ "Cloud = secure by default" → ✅ **Shared responsibility ALWAYS**
2. ⚠️ "Provider patches everything" → ✅ **You patch OS+ in IaaS**
3. ⚠️ "SaaS = no security concerns" → ✅ **You still manage data & access**
4. ⚠️ "RTO & RPO are the same" → ✅ **RTO=Time, RPO=Data**
5. ⚠️ "Hybrid is always best" → ✅ **Depends on requirements**
6. ⚠️ "Public cloud is insecure" → ✅ **Can be very secure with right controls**
7. ⚠️ "Elasticity = Scalability" → ✅ **Elastic=auto, Scalable=manual/auto**
8. ⚠️ "Portability = Interoperability" → ✅ **Portability=move, Interop=work together**
9. ⚠️ "Multi-tenancy = insecure" → ✅ **Isolation makes it secure**
10. ⚠️ "SLA = Security controls" → ✅ **SLA = uptime/performance**

---

## ✅ Progress Tracker

[ ] Service models mastered
[ ] Shared responsibility clear
[ ] NIST 5 essentials memorized
[ ] DR metrics (RTO/RPO) understood
[ ] Design principles differentiated
[ ] 20 practice questions @ 80%+



---

## 🔗 Next Steps
- [ ] [Domain 1 Quiz](Domain-1-Quiz) ← Test your knowledge
- [ ] [Domain 2 Cheat Sheet](Domain-2-Cheat-Sheet) ← Next highest weight!
- [ ] [Back to Main Nav](Home)