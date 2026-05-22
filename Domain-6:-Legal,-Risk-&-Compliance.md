
### *~10% of Exam • Contracts & Regulations*

> 💡 **Mnemonic**: **L.A.W.** → Laws, Audits, Written Agreements  
> 📝 **Back to**: [[Home]]

---

## 🎯 In 10 Seconds
- **Contracts**: Define data ownership, breach notification, right to audit, exit strategy
- **Audits**: SOC 2 Type 1 (Point-in-time) vs Type 2 (Period of time)
- **Sovereignty**: Data residency vs Data localization laws
- **Risk**: Identify → Assess → Treat → Monitor

---

## 📝 Cloud Contract Essentials

| Clause | What to Look For | Why It Matters |
|--------|------------------|----------------|
| **Data Ownership** | "Customer retains all rights" | Prevents vendor claiming your data |
| **Breach Notification** | Timeline (e.g., 72 hrs) | Legal compliance (GDPR/HIPAA) |
| **Right to Audit** | "Annual 3rd-party audit" | Verify security controls |
| **Data Location** | "Data stored in [Region]" | Compliance with sovereignty laws |
| **Exit Strategy** | "Data return + destruction cert" | Avoid vendor lock-in |
| **SLA** | Uptime %, Penalty credits | Business continuity guarantee |

---

## 🔍 Audit & Compliance Frameworks

| Framework | Type | Focus |
|-----------|------|-------|
| **SOC 2 Type I** | Point-in-time | "Are controls designed properly?" |
| **SOC 2 Type II** | Over time (6-12 mo) | "Are controls operating effectively?" |
| **ISO 27001** | ISMS Certification | Risk-based global security standard |
| **FedRAMP** | US Gov Cloud | NIST 800-53 based, mandatory for federal |
| **PCI-DSS** | Payment Cards | 12 requirements, annual ROC for Level 1 |

> 💡 **Memory Hook**: *SOC 1 = Financial | SOC 2 = Security/Trust*

---

## 🌍 Data Sovereignty & Cross-Border

| Term | Meaning | Example |
|------|---------|---------|
| **Data Residency** | Where data is physically stored | "Store data in Frankfurt DC" |
| **Data Sovereignty** | Laws that apply to the data | "EU GDPR applies if EU citizen" |
| **Data Localization** | Data CANNOT leave country | "Russia, China banking laws" |

### GDPR Key Points
- **Breach notification**: 72 hours
- **DPO required**: Large-scale processing
- **Penalties**: Up to 4% global revenue
- **Data subjects**: Right to access, rectify, erase, port

---

## ⚖️ eDiscovery & Legal Hold

- **Challenge**: Cloud data is distributed, multi-tenant, encrypted
- **Legal Hold**: Freezes deletion/modification of data for litigation
- **Best Practice**: Include eDiscovery clauses in CSP contract upfront

---

## 🚨 Top 5 Exam Traps
1. ⚠️ "SOC 1 = Security" → ✅ **FALSE** (SOC 1 = Financial)
2. ⚠️ "Type I = over time" → ✅ **FALSE** (Type I = Snapshot)
3. ⚠️ "Data sovereignty = physical location" → ✅ **FALSE** (That's residency)
4. ⚠️ "You own backups, CSP owns data" → ✅ **FALSE** (YOU own everything)
5. ⚠️ "Audits fix security" → ✅ **FALSE** (Audits verify, operations fix)