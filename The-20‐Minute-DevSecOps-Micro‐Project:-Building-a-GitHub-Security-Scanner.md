
This step-by-step tutorial will guide you through building your very first Automated Code Scanner (## DevSecOps Pipeline).
To keep this completely neurodivergent-friendly and avoid burnout, this project requires zero cloud configuration, zero cost, and zero complex environment setup. We will use GitHub's free browser interface and a pre-made vulnerable codebase.

------------------------------
## 🚀 The 20-Minute DevSecOps Micro-Project: Building a GitHub Security Scanner## 

## 🎯 The Goal
To build an automated security gate that instantly scans application code for critical vulnerabilities (like hardcoded passwords or injection flaws) every time a developer changes the code.


## 🧰 Prerequisites

* A free GitHub account
* A web browser (Chrome, Firefox, Safari, etc.)
* Estimated Time: 15–20 minutes

------------------------------

## 🛠️ Step 1: Clone the "Vulnerable" Code (The Target)
Instead of writing an application from scratch (which triggers ADHD executive dysfunction), you are going to copy an existing repository that is purposely riddled with security flaws.

   1. Log into your GitHub account.
   2. Navigate to this open-source, intentionally vulnerable repository: https://github.com (Damn Vulnerable WordPress Application) or https://github.com.
   3. In the top-right corner of the page, click the Fork button.
   4. Leave the default settings as they are and click Create Fork.

✨ Dopamine Hit: You now have a complete codebase living in your account to experiment on, with zero lines of code written.

------------------------------

## 🛠️ Step 2: Create the Automation Pipeline (The Engine)
GitHub Actions allows you to automate tasks using simple configuration files. We are going to build a pipeline using Semgrep, a lightning-fast, highly visual open-source static analysis (SAST) tool.

   1. Inside your newly forked repository on GitHub, click on the Actions tab at the top of the page.
   2. You will see a welcome screen. Click the link that says "set up a workflow yourself" (usually near the top or under a manual setup section).
   3. GitHub will open a text editor displaying a blank file named main.yml.
   4. Delete everything inside that text editor.

------------------------------

## 🛠️ Step 3: Insert the Scanner Guardrails (The Code)
Copy and paste the exact text block below into that GitHub browser text editor.
Note for Dyslexia: Do not worry about spacing or indentation here; this template is pre-formatted and ready to run.

name: DevSecOps-Code-Scanner
on:
  push:
    branches: [ "main", "master" ]
  pull_request:
    branches: [ "main", "master" ]
jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository code
        uses: actions/checkout@v4

      - name: Run Semgrep Security Scan
        uses: semgrep/semgrep-action@v1
        with:
          config: p/security-audit

## 🧠 What did you just build?

* on: [push]: This tells GitHub, "Watch this repository. The second anyone pushes new code, wake up."
* runs-on: ubuntu-latest: This spins up a clean, isolated virtual machine in the background to do the work.
* uses: semgrep...: This pulls down the security scanner and runs a comprehensive security-audit rulebook against your code.

------------------------------

## 🛠️ Step 4: Deploy and Watch it Work (The Reward)
Now, let's turn the machine on.

   1. In the top right corner of the editor, click the green Commit changes... button.
   2. Click the green Commit changes confirmation button in the pop-up box.
   3. Immediately click on the Actions tab at the top of your screen again.
   4. You will see a running workflow named "DevSecOps-Code-Scanner" with a yellow spinning circle next to it.
   5. Click on that running workflow, then click on the security-scan job block on the left side of the screen.

Watch the console text stream in. Within 60 seconds, the yellow circle will turn into a Red X.
Do not panic! In DevSecOps, a Red X means your scanner successfully intercepted real vulnerabilities before they could make it to production.

------------------------------
## 🛠️ Step 5: Read the Findings (The Learning Phase)

   1. Scroll down the console log window and click the little drop-down arrow next to "Run Semgrep Security Scan".
   2. You will see a highly visual list of security flaws found in the codebase.
   3. Look for terms like "Hardcoded credential", "SQL Injection", or "Cross-Site Scripting (XSS)".
   4. Semgrep will show you the exact line of code where the error is and explain why it is dangerous.

------------------------------

## 🛑 _**Stop and Celebrate (Enforcing the Burnout Rule)**_
You have just successfully deployed a functional Static Application Security Testing (SAST) pipeline. Your 20-minute timer is up. Step away from the computer, grab a glass of water, and let your brain process the win.


Next micro-step --> We can look at how to
* Add a container vulnerability scanner [(Trivy)](https://github.com/as70023333/certification_prep/wiki/The-10%E2%80%90Minute-Sabotage-Plan) to this exact same pipeline
* How to fix one of the code flaws to make the pipeline turn green!

