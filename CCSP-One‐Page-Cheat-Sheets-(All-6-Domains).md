 DOMAIN 1: Cloud Concepts, Architecture & Design (19%)

╔══════════════════════════════════════════════════════════════╗
║  DOMAIN 1: CLOUD CONCEPTS, ARCHITECTURE & DESIGN (19%)       ║
║  "C.L.O.U.D." → Concepts, Layers, Ownership, Use cases, DR  ║ 
╚══════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────┐
│ 🌥️ NIST 5 ESSENTIALS (MEMORIZE!)                            │
├─────────────────────────────────────────────────────────────┤
│ 1. On-demand self-service        → Get it yourself          │
│ 2. Broad network access          → Anywhere, any device     │
│ 3. Resource pooling              → Multi-tenant             │
│ 4. Rapid elasticity              → Scale fast               │
│ 5. Measured service              → Pay-per-use              │
│                        MNEMONIC: "O.B.R.R.M"                │
│                 "Oh Boy, Rob Runs Machines"                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 🏗️ SERVICE MODELS (WHO MANAGES WHAT?)                       │
├─────────────────────────────────────────────────────────────┤
│  IaaS    │ You: OS, Apps, Data, Config                      │
│  (Most   │ Provider: Physical, Network, Hypervisor          │
│  control)│ Example: AWS EC2, Azure VMs                      │
├─────────────────────────────────────────────────────────────┤
│  PaaS    │ You: Apps, Data                                  │
│          │ Provider: Runtime, OS, Infrastructure            │
│          │ Example: Google App Engine, Heroku               │
├─────────────────────────────────────────────────────────────┤
│  SaaS    │ You: Nothing (just data/config)                  │
│  (Least  │ Provider: Everything                             │
│  control)│ Example: Gmail, Salesforce, O365                 │
│                        "I Provide Services"                  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 🏢 DEPLOYMENT MODELS                                        │
├─────────────────────────────────────────────────────────────┤
│  Public     │ Shared, internet, cheapest (AWS, Azure)       │
│  Private    │ Dedicated, expensive, max control             │
│  Community  │ Shared by orgs with common goals              │
│  Hybrid     │ Mix of above (most common in enterprise)      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 🎨 DESIGN PRINCIPLES (I.P.R.R.)                             │
├─────────────────────────────────────────────────────────────┤
│  Interoperability  │ Systems work together                  │
│  Portability       │ Move between providers                 │
│  Reversibility     │ Leave & delete everything              │
│  Resilience        │ Bounce back from failure               │
│            "I Prefer Reliable Rainbows"                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 🆘 DR/BCDR - CRITICAL NUMBERS                               │
├─────────────────────────────────────────────────────────────┤
│  RTO (Recovery Time Objective)     │ MAX downtime           │
│  RPO (Recovery Point Objective)    │ MAX data loss          │
│  MTTR (Mean Time to Repair)        │ Avg fix time           │
│  MTBF (Mean Time Between Failures) │ Reliability metric     │
│                        RTO = TIME | RPO = DATA              │
└─────────────────────────────────────────────────────────────┘

⚡ EXAM TRAPS:
• "Most control?" → IaaS
• "Least management?" → SaaS
• "Legacy app migration?" → IaaS or Hybrid
• Cloud ≠ automatic security → SHARED RESPONSIBILITY