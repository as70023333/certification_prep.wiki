### *~20% of Exam • Highest Weight!*

> 💡 **Mnemonic**: **D.A.T.A.** → Discover, Apply, Track, Archive/Destroy  
> 📝 **Back to**: [[Home]]

---

## 🎯 In 10 Seconds
- **Lifecycle**: Create → Store → Use → Share → Archive → Destroy
- **Encryption States**: Rest (AES-256), Transit (TLS 1.2+), Use (Homomorphic/HARDEST)
- **Key Mgmt**: BYOK = You control keys; Provider-managed = Easier but less control
- **Destruction**: Crypto-shred = FASTEST in cloud

---

## 🔄 Data Lifecycle Phases

| Phase | Action | Key Control |
|-------|--------|-------------|
| **CREATE** | Data is born | 🏷️ Classify & Label |
| **STORE** | At rest | 🔒 Encrypt (AES-256) |
| **USE** | Processed in memory | 🛡️ DLP, IRM, Memory encryption |
| **SHARE** | Moving across network | 🌐 TLS, Secure APIs |
| **ARCHIVE** | Long-term storage | 📜 Retention policies, Legal holds |
| **DESTROY** | Gone forever | 💀 Crypto-shred (Cloud) |

🧠 **Mnemonic**: *"Cats Sleep Under Soft Always Dreaming"*

---

## 🔐 Encryption States

| State | Technology | Difficulty | Notes |
|-------|------------|------------|-------|
| **At Rest** | AES-256, RSA | ✅ Easy | Disks, DBs, Object storage |
| **In Transit** | TLS 1.2+, IPsec | ✅ Easy | Never use deprecated SSL |
| **In Use** | Homomorphic, Confidential Computing | ⚠️ HARDEST | Must decrypt to process → exposed in RAM |

---

## 🔑 Key Management Options

| Approach | Control | Effort | Best For |
|----------|---------|--------|----------|
| **Provider-Managed** | Low | Low | Low-sensitivity data |
| **BYOK** (Bring Your Own Key) | High | Medium | Compliance, regulated data |
| **HYOK** (Hold Your Own Key) | Max | High | Air-gapped, top-secret |
| **HSM** (Hardware Security Module) | Max | Medium-High | FIPS 140-2 compliance, PCI-DSS |

> 💡 **Rule**: Your keys = your responsibility. Lose the key = lose the data forever.

---

## 💀 Data Destruction in Cloud

| Method | How It Works | Cloud Viable? |
|--------|--------------|---------------|
| **Crypto-shred** | Delete encryption key | ✅ **YES - Fastest!** |
| **Overwriting** | Write 0s/1s multiple passes | ❌ No (Can't guarantee physical media) |
| **Degaussing** | Strong magnetic field | ❌ No (Only HDD/Tape, not SSD) |
| **Physical** | Shred/Incinerate | ❌ No (No physical access in cloud) |

⚠️ **Exam Trap**: "Overwriting works in cloud" → **FALSE!** You don't control the physical disk.

---

## 🛡️ DLP & Privacy Quick Reference

| Type | Location | Example |
|------|----------|---------|
| **Network DLP** | Egress points | Block credit card upload |
| **Endpoint DLP** | Devices (laptop/phone) | Block USB copy, Print |
| **Storage DLP** | Databases/File servers | Scan for PII patterns |
| **Cloud DLP** | SaaS apps (O365, Slack) | Prevent public S3 bucket |

### Privacy Laws
| Law | Region | Key Right | Max Fine |
|-----|--------|-----------|----------|
| **GDPR** | EU | Right to Erasure | 4% global revenue |
| **CCPA** | California | Right to Opt-Out | $7,500/violation |
| **HIPAA** | US (Health) | Access/Amendment | $1.5M/year |

---

## 🚨 Top 5 Exam Traps
1. ⚠️ "Classify at archive" → ✅ **FALSE** (Classify at CREATION)
2. ⚠️ "Tokenization = encryption" → ✅ **FALSE** (Format-preserving substitution)
3. ⚠️ "DLP blocks everything" → ✅ **FALSE** (Tune to avoid false positives)
4. ⚠️ "GDPR max fine = $10M" → ✅ **FALSE** (4% global revenue)
5. ⚠️ "Data in use is easy" → ✅ **FALSE** (Hardest to secure)