# 🔷 Domain 5: Cloud Security Operations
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

## 🚨 Incident Response Lifecycle (NIST)

```mermaid
graph LR
    A[1. Preparation<br/>Plans, Tools, Training] --> B[2. Detection & Analysis]
    B --> C[3. Containment<br/>Isolate & Stop Spread]
    C --> D[4. Eradication<br/>Remove Threat]
    D --> E[5. Recovery<br/>Restore Systems]
    E --> F[6. Lessons Learned<br/>Post-Mortem]
    F -.-> A

💡 Exam Tip: Forensics in cloud is HARD (no physical access). Plan BEFORE the incident!
