# 📚 CCSP Study Guide: Table of Contents  
### *ADHD & Dyslexia-Optimized Format*

> ✨ **Designed for Neurodivergent Learning**  
> • 🔍 **Scannable**: Clear headings, emoji anchors, short bullets  
> • 🧩 **Chunked**: One concept per line, no walls of text  
> • 🎯 **Action-Oriented**: "Try this" prompts > passive reading  
> • 🔗 **Non-Linear**: Jump anywhere, start anywhere  
> • ✅ **Progress-Tracking**: Checkboxes for dopamine hits  
> • 🧠 **Memory-Supportive**: Mnemonics, analogies, visuals  

---

## 🚀 Quick Start: Pick Your Entry Point

| If you want… | Click Here | Why |
|-------------|-----------|-----|
| ⚡ Fast win | [1.5 Shared Responsibility](#15) | High-yield, one visual, exam favorite |
| 🔐 Practical focus | [4.7 IAM Solutions](#47) | Real-world useful, clear patterns |
| 🎨 Visual learner | [2.1 Data Lifecycle](#21) | Draw it, don't memorize it |
| 🔄 Review mode | [5.2 Incident Response](#52) | Step-by-step process, easy to chunk |
| 🆕 Foundation first | [Domain 1 Full](#domain-1) | Builds base, logical flow |

---

## 🗂️ Domain Overview (Jump Links)

| Domain | Anchor | Focus | Exam Weight* |
|--------|--------|-------|-------------|
| [1️⃣ Cloud Concepts](#domain-1) | `#domain-1` | Models, architecture, shared responsibility | ~23% |
| [2️⃣ Data Security](#domain-2) | `#domain-2` | Lifecycle, encryption, classification | ~20% |
| [3️⃣ Platform Security](#domain-3) | `#domain-3` | Compute, network, storage controls | ~17% |
| [4️⃣ App Security](#domain-4) | `#domain-4` | SDLC, testing, **IAM (4.7)** | ~15% |
| [5️⃣ Security Ops](#domain-5) | `#domain-5` | Monitoring, IR, DR/BCP | ~15% |
| [6️⃣ Legal & Compliance](#domain-6) | `#domain-6` | Laws, audits, contracts | ~10% |

*\*Approximate – focus on high-weight domains first if short on time*

---

## 🌩️ Domain 1: Cloud Concepts, Architecture & Design  
<a id="domain-1"></a>

### ✅ Core Topics (Check as you go)
- [ ] **1.1 Service Models**: IaaS / PaaS / SaaS  
  → 💡 *Mnemonic*: **I**nfrastucture → **P**latform → **S**oftware (bottom-up)  
  → 🎯 *Try this*: Name one app you use for each model  

- [ ] **1.2 Deployment Models**: Public / Private / Hybrid / Community  
  → 🎨 *Visual*: Draw 4 boxes, color-code by use case  
  → 🧠 *Memory hook*: **H**ybrid = **H**as both ☁️ + 🏢  

- [ ] **1.3 Reference Architecture** (NIST/CSA)  
  → 📦 *Chunk it*: Study just the "actors" today (Cloud Consumer, Provider, Broker…)  
  → 🔗 *Anchor*: [Link to simple diagram]  

- [ ] **1.4 Design Principles**  
  → ✨ *Key terms*: Scalability • Elasticity • Resilience • Fault Tolerance  
  → 🎯 *Try this*: Pick ONE principle. Google "cloud example of [principle]". Done. ✅  

- [ ] **⭐ 1.5 Shared Responsibility Model** <a id="15"></a>  
  → 🎨 *Visual aid*: Two-column table: **CSP** | **You**  
  → 💡 *Exam tip*: This appears in EVERY domain. Master this first.  
  → 🎯 *Try this*: For SaaS, list 3 things YOU still control (e.g., data, access, MFA)  

- [ ] **1.6 Migration Strategies** (Rehost, Replatform, Refactor…)  
  → 🚗 *Analogy*: Moving houses:  
    - Rehost = Carry boxes as-is  
    - Replatform = New house, same furniture  
    - Refactor = Redesign everything  
  → 🧠 *Mnemonic*: **R**e**h**ost = **H**aul it  

> 🛑 *Pause point*: If this feels heavy, stop after 1.5. You've got the high-yield piece.

---

## 🔐 Domain 2: Cloud Data Security  
<a id="domain-2"></a>

- [ ] **2.1 Data Lifecycle** <a id="21"></a>  
  → 🎨 *Draw this*: 🔄 Create → Store → Use → Share → Archive → Destroy  
  → 💡 *Memory hook*: **C**ats **S**leep **U**nder **S**oft **A**lways **D**reaming  

- [ ] **2.2 Data Classification**  
  → 🏷️ *Levels*: Public • Internal • Confidential • Restricted  
  → 🎯 *Try this*: Label 3 files on your desktop right now  

- [ ] **2.3 Encryption Basics**  
  → 🔒 *Three states*:  
    - **At rest** = locked safe  
    - **In transit** = armored truck  
    - **In use** = working behind glass (hardest)  
  → 🧠 *Mnemonic*: **R**est • **T**ransit • **U**se = **RTU** ("Ready To Use")  

- [ ] **2.4 Key Management**  
  → 🔑 *Key terms*: BYOK (Bring Your Own Key) • HYOK • KMIP  
  → 💡 *Simple take*: BYOK = You control the key. That's the core.  

- [ ] **2.5 Data Masking / Tokenization**  
  → 👁️ *Example*: `4111-****-****-1234` = masking  
  → 🎯 *Try this*: Find one masked number in your email. Notice the pattern.  

- [ ] **2.6 Privacy Regulations**  
  → 🌍 *Quick reference*:  
    - GDPR = EU • Strong user rights  
    - CCPA = California • Opt-out focus  
    - HIPAA = US health data  
  → 🧠 *Memory hook*: **G**et **D**ata **R**ights (**GDPR**)  

> ✅ *Progress check*: Did you complete ONE checkbox? That's a win.

---

## 🏗️ Domain 3: Cloud Platform & Infrastructure Security  
<a id="domain-3"></a>

- [ ] **3.1 Compute Security**  
  → 🖥️ *Types*: VMs • Containers • Serverless  
  → 🎨 *Visual*: Apartment (VM) vs. Hotel room (Container) vs. Uber (Serverless)  

- [ ] **3.2 Network Security**  
  → 🔐 *Key controls*: VPC • Security Groups • WAF • IDS/IPS  
  → 💡 *Analogy*: VPC = gated community; Security Group = apartment door lock  

- [ ] **3.3 Storage Security**  
  → 📦 *Types*: Object (S3) • Block (EBS) • File (EFS)  
  → 🎯 *Try this*: Which does your phone use for photos? (Object storage!)  

- [ ] **3.4 Physical/Environmental Controls**  
  → 🏢 *Remember*: Cloud ≠ no physical security. CSPs handle this.  

- [ ] **3.5 Hardware Security Modules (HSMs)**  
  → 🔐 *Simple*: Dedicated box for crypto keys. FIPS 140-2 validated.  

- [ ] **3.6 IaC Security**  
  → 🤖 *Tools*: Terraform • CloudFormation • Ansible  
  → 💡 *Key idea*: Scan code BEFORE deploying. Shift left!  

> 🔄 *Review tip*: Pick ONE section per study session. Depth > breadth.

---

## 🧩 Domain 4: Cloud Application Security  
<a id="domain-4"></a>

- [ ] **4.1 Secure SDLC / DevSecOps**  
  → 🔄 *Phases*: Plan → Code → Build → Test → Release → Deploy → Operate  
  → 💡 *Key shift*: Security in EVERY phase, not just at the end  

- [ ] **4.2 Application Testing**  
  → 🔍 *Types*:  
    - **SAST** = Static (code review)  
    - **DAST** = Dynamic (running app)  
    - **SCA** = Software Composition (libraries)  
  → 🧠 *Mnemonic*: **S**ee **A**head (**SAST**) • **D**rive **A**fter (**DAST**)  

- [ ] **4.3 API Security**  
  → 🔑 *Basics*: AuthN/Z • Rate limiting • Input validation • HTTPS  
  → 🎯 *Try this*: Check one API you use. Does it use HTTPS? ✅  

- [ ] **4.4 OWASP Top 10**  
  → 🎯 *Focus on 3 first*:  
    1. Broken Access Control  
    2. Cryptographic Failures  
    3. Injection  
  → 🧠 *Memory hook*: **B**ad **C**ontrols **C**ause **C**rashes  

#### 🔑 Module 4.7: Design IAM Solutions <a id="47"></a>  
*(Your Focus Area – High-Yield)*

- [ ] **4.7.1 Identity Federation**  
  → 🔗 *Protocols*:  
    - **SAML** = Enterprise SSO (XML-based)  
    - **OIDC/OAuth** = Modern apps (JSON/REST)  
  → 🎨 *Visual*: SAML = "Old reliable truck" • OIDC = "Sleek electric car"  

- [ ] **4.7.2 MFA & Adaptive Auth**  
  → 🔐 *Factors*: Something you **know** (pwd) • **have** (phone) • **are** (biometric)  
  → 💡 *Exam tip*: MFA is NON-NEGOTIABLE for privileged access  

- [ ] **4.7.3 RBAC vs. ABAC**  
  → 👥 *RBAC*: Access by **Role** (Manager, Dev, Analyst)  
  → 🎯 *ABAC*: Access by **Attributes** (Dept=Finance + Location=HQ + Time=9-5)  
  → 🧠 *Mnemonic*: **R**ole = **R**igid • **A**ttribute = **A**daptive  

- [ ] **4.7.4 Privileged Access Management (PAM)**  
  → 🔑 *Key idea*: Least privilege • Just-in-time access • Session monitoring  
  → 🎯 *Try this*: Think of one account at work that should have PAM.  

- [ ] **4.7.5 Identity Lifecycle**  
  → 🔄 *Stages*: Joiner → Mover → Leaver  
  → 💡 *Simple story*: Hire → Promote/Transfer → Terminate  
  → 🎨 *Draw it*: Three stick figures with arrows  

> ⭐ *IAM Pro Tip*: This module connects to Domains 1, 2, 4, and 5. Master it early.

---

## 🛡️ Domain 5: Cloud Security Operations  
<a id="domain-5"></a>

- [ ] **5.1 Logging & Monitoring**  
  → 📊 *Key tools*: CloudTrail • CloudWatch • SIEM • CSPM  
  → 💡 *Core idea*: You can't protect what you can't see  

- [ ] **⭐ 5.2 Incident Response** <a id="52"></a>  
  → 🔄 *NIST 6 Steps*:  
    1. Preparation  
    2. Detection & Analysis  
    3. Containment  
    4. Eradication  
    5. Recovery  
    6. Lessons Learned  
  → 🧠 *Mnemonic*: **P**eople **D**on't **C**ry **E**very **R**are **L**oss  

- [ ] **5.3 Digital Forensics**  
  → ⚠️ *Cloud challenge*: Limited physical access • Shared infrastructure  
  → 💡 *Key takeaway*: Plan for forensics BEFORE an incident  

- [ ] **5.4 DR/BCP**  
  → 🎯 *Key terms*: RTO (Recovery Time) • RPO (Recovery Point)  
  → 🎨 *Visual*: RTO = "How fast?" • RPO = "How much data loss?"  

- [ ] **5.5 Patch & Vulnerability Management**  
  → 🔄 *Cycle*: Scan → Prioritize → Patch → Verify  
  → 💡 *Cloud tip*: Use automation where possible  

- [ ] **5.6 Automation & Orchestration**  
  → 🤖 *Tools*: SOAR • Lambda • Event-driven responses  
  → 🎯 *Try this*: Name one repetitive task you could automate  

---

## ⚖️ Domain 6: Legal, Risk & Compliance  
<a id="domain-6"></a>

- [ ] **6.1 Risk Management**  
  → 📊 *Framework*: Identify → Assess → Treat → Monitor  
  → 💡 *Simple*: What can go wrong? How bad? What will we do?  

- [ ] **6.2 Contracts & SLAs**  
  → 📝 *Key clauses*: Data ownership • Breach notification • Exit strategy  
  → 🎯 *Try this*: Find one SLA you have (even personal). What does it promise?  

- [ ] **6.3 Audit Types**  
  → 🔍 *Types*: Internal • External • Third-party (SOC 2, ISO 27001)  
  → 🧠 *Memory hook*: **S**OC 2 = **S**ecurity **O**perations **C**heck  

- [ ] **6.4 Compliance Standards**  
  → 🌐 *Quick reference*:  
    - ISO 27001 = International ISMS  
    - SOC 2 = Trust Services Criteria  
    - FedRAMP = US Government cloud  
    - PCI-DSS = Payment cards  
  → 🎯 *Focus*: Know the PURPOSE of each, not every control  

- [ ] **6.5 eDiscovery & Legal Hold**  
  → ⚖️ *Key idea*: Cloud data CAN be legally held. Plan for it.  

- [ ] **6.6 Privacy Regulations**  
  → 🔄 *Revisit*: GDPR • CCPA • HIPAA (from Domain 2)  
  → 💡 *Exam tip*: Focus on CROSS-BORDER data flow rules  

---

## 🧭 Flexible Study Strategies (ADHD/Dyslexia-Optimized)

### 🎯 The "Hyperfocus" Method
```
1. Pick ONE checkbox that interests you RIGHT NOW  
2. Set timer: 15 minutes  
3. Dive in. Take notes YOUR way (voice, sketch, bullets)  
4. Timer ends → Stop or continue (no guilt either way)  
```

### 🔄 The "Spiral Review" Method
```
Day 1: Read 1.5 Shared Responsibility → 1 checkbox ✅  
Day 3: Re-read 1.5 + add 2.1 Data Lifecycle → 2 checkboxes ✅  
Day 7: Connect 1.5 + 2.1 + 4.7 IAM → See the pattern ✅  
```

### 🎨 The "Visual First" Method
```
• Draw the Shared Responsibility model  
• Color-code the Data Lifecycle  
• Sketch an IAM flow diagram  
• Add text labels LATER if helpful  
```

### 🐢 The "Low Spoon" Method (When energy is low)
```
• Read ONLY the emoji + bold text in one section  
• OR: Listen to one bullet via text-to-speech  
• OR: Check one box by just reading the title  
→ That COUNTS. Seriously. ✅  
```

---

## ♿ Accessibility Features (Built-In)

### ✅ Format Choices
- **Headings**: Clear H2/H3 hierarchy for screen readers & scanning  
- **Links**: Anchor links for instant jump navigation  
- **Bullets**: One idea per line; max 2 short sentences  
- **Emphasis**: **Bold** for key terms, *italics* for examples (not color-dependent)  
- **Emoji**: Visual anchors for scanning (🔑 = IAM, 🔐 = encryption, etc.)  
- **Checkboxes**: Progress tracking + dopamine reinforcement  

### 🛠️ Recommended Tools
| Need | Tool Suggestion |
|------|----------------|
| Text-to-speech | NaturalReader, Voice Dream, OS built-in TTS |
| Dyslexia font | OpenDyslexic (browser extension) |
| Focus timer | Forest, Focus To-Do, simple phone timer |
| Note-taking | Voice memos, bullet journal, GitHub Issues |
| Visual aids | Excalidraw, Miro, pen + paper |

### 🧘 Regulation Prompts (Use Anytime)
```
🌬️ Breathe: 4 sec in → 6 sec out (x3)  
👀 20-20-20: Every 20 min, look 20 ft away for 20 sec  
🤲 Ground: Name 3 things you see • 2 you feel • 1 you hear  
🛑 Permission: "I can stop now. I can return later. Both are valid."  
```

---

## 🏁 Final Encouragement

> 💙 **Remember**:  
> • Your brain is not broken. It learns differently.  
> • Progress is not linear. Some days = 1 checkbox. That's enough.  
> • You already know more than you think. Connect the dots gently.  
> • This certification is a tool. Your wellbeing is the priority.  

> 🎯 **You've got this. One checkbox at a time.** ✅

