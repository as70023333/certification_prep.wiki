### *~15% of Exam • SDLC, OWASP & Testing*

> 💡 **Mnemonic**: **A.D.A.P.T.** → Assess, Design, Automate, Protect, Test  
> 📝 **Back to**: [[Home]]

---

## 🎯 In 10 Seconds
- **Secure SDLC**: "Shift Left" = security in Requirements & Design phases
- **Testing**: SAST (Code/White-box) vs DAST (Running/Black-box) vs SCA (Libraries)
- **OWASP Top 10**: Broken Access Control is #1
- **IAM**: Federation (SAML/OIDC), RBAC vs ABAC, MFA always required

---

## 🛡️ Secure SDLC & Testing

| Phase | Security Activity |
|-------|-------------------|
| **Requirements** | Define security & privacy needs |
| **Design** | Threat modeling, Architecture review |
| **Develop** | Secure coding, SAST (Static) |
| **Test** | DAST (Dynamic), Pen testing, SCA |
| **Deploy** | IaC scanning, Config management |
| **Maintain** | Patching, Monitoring, WAF |

### Testing Types Cheat Sheet
| Type | When | How | Analogy |
|------|------|-----|---------|
| **SAST** | Code review (Static) | Analyzes source code | Reading blueprints |
| **DAST** | Runtime (Dynamic) | Attacks running app | Stress testing bridge |
| **SCA** | Dependencies | Checks 3rd-party libs | Checking ingredients |
| **IAST** | Runtime (Interactive) | Agent in app (Gray-box) | Blueprints + Stress test |

---

## 🐛 OWASP Top 10 (Focus on Top 5)
1. **Broken Access Control** (Most critical)
2. **Cryptographic Failures** (Weak/missing encryption)
3. **Injection** (SQLi, XSS, Command injection)
4. **Insecure Design** (Flawed architecture)
5. **Security Misconfiguration** (Default passwords, open ports)

---

## 🔐 IAM Solutions (Module 4.7)

### Authentication & Federation
| Protocol | Format | Best For |
|----------|--------|----------|
| **SAML** | XML | Enterprise SSO (Old reliable) |
| **OIDC/OAuth 2.0** | JSON/REST | Modern web/mobile apps (ID token + Access token) |

### Authorization Models
| Model | Logic | Best For |
|-------|-------|----------|
| **RBAC** (Role-Based) | Access by Role (Admin, User) | Simple, stable orgs |
| **ABAC** (Attribute-Based) | Access by Context (Role + Time + Location) | Complex, dynamic environments |

> 💡 **Memory Hook**: *RBAC = Rigid | ABAC = Adaptive*

---

## 🚨 Top 5 Exam Traps
1. ⚠️ "SAST tests running apps" → ✅ **FALSE** (DAST does)
2. ⚠️ "OAuth is for authentication" → ✅ **FALSE** (OAuth = Authorization; OIDC = AuthN)
3. ⚠️ "Shift Right = better security" → ✅ **FALSE** (Shift LEFT)
4. ⚠️ "ABAC is easier to manage" → ✅ **FALSE** (More complex than RBAC)
5. ⚠️ "API keys are secure for long-term auth" → ✅ **FALSE** (Use tokens/OAuth)