### *~15% of Exam • IR, Logging & DR*

> 💡 **Mnemonic**: **O.P.S.** → Observe, Protect, Respond  
> 📝 **Back to**: [[Home]]

---

## 🎯 In 10 Seconds
- **Logging**: CloudTrail (APIs), VPC Flow Logs (Network), Config changes
- **IR Lifecycle**: Prep → Detect → Contain → Eradicate → Recover → Lessons Learned
- **Backups**: 3-2-1 Rule. Test restores regularly!
- **Patching**: Provider patches infra; YOU patch guest OS & apps

---

## 📊 Backup & Recovery

| Metric | Definition | Formula/Rule |
|--------|------------|--------------|
| **3-2-1 Rule** | Backup strategy | 3 copies, 2 media types, 1 offsite |
| **RPO** | Max data loss | Drives backup frequency |
| **RTO** | Max downtime | Drives DR solution cost |
| **MTTR** | Avg time to fix | Improves with automation |

### Backup Types

| Type | What it Copies | Restore Speed | Storage Used |
|------|----------------|---------------|--------------|
| **Full** | Everything | Fastest | Most |
| **Incremental** | Changes since last backup | Slowest | Least |
| **Differential** | Changes since last FULL | Medium | Medium |

---

## 🔍 Logging & Monitoring

| Log Type | Purpose | Tool Example |
|----------|---------|--------------|
| **CloudTrail/Activity** | Who did what, when? (API calls) | AWS CloudTrail, Azure Activity Log |
| **VPC Flow Logs** | Network traffic metadata | IP, Port, Protocol (NOT payload) |
| **Config** | Resource state & drift | AWS Config, Azure Policy |
| **App/OS** | Performance & errors | CloudWatch, Datadog, Splunk |

> 💡 **Rule**: Logs must be **IMMUTABLE** (write-once) to be forensically valid.

---

## 🚨 Top 5 Exam Traps

1. ⚠️ "Containment first" → ✅ **FALSE** (Preparation happens BEFORE)
2. ⚠️ "Logs store full packet data" → ✅ **FALSE** (Flow logs = metadata only)
3. ⚠️ "Incremental backup = fastest restore" → ✅ **FALSE** (Full backup restores fastest)
4. ⚠️ "Provider patches guest OS" → ✅ **FALSE** (YOU do in IaaS/PaaS)
5. ⚠️ "Forensics = easy in cloud" → ✅ **FALSE** (Limited physical access)


---

## 🚨 Incident Response Lifecycle (NIST)

```mermaid
graph LR
    A[1. Preparation<br/>Plans, Tools, Training] --> B[2. Detection & Analysis]
    B --> C[3. Containment<br/>Isolate & Stop Spread]
    C --> D[4. Eradication<br/>Remove Threat]
    D --> E[5. Recovery<br/>Restore Systems]
    E --> F[6. Lessons Learned<br/>Post-Mortem]
    F -.-> A