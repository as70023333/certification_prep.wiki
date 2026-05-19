## 🧠 DevSecOps Micro-Project: The 15-Minute Automated Code Scanner

[optimized for ADHD/Dyslexia]

[ Step 1: Copy Code ] ──► [ Step 2: Paste Scanner ] ──► [ Step 3: See Flaws ]

## 🎯 What are you building?
An automatic "Security Guard" for code. Whenever a developer updates code, your scanner instantly checks it for hidden passwords and security bugs.

* Cost: $0
* Setup: 100% in your internet browser (No terminal or installation needed)
* Time limit: 15 minutes max.

------------------------------
## 🛠️ Step 1: Grab the Target Code
ADHD Brain: We are skipping the boring setup and going straight to the fun part.

   1. Open GitHub and log in.
   2. Go to this ready-made project link: https://github.com
   3. Look at the top right of the page. Click the Fork button.
   4. Click the green Create Fork button.

🟢 Result: You now have a complete, intentionally vulnerable codebase safely copied into your own account.
------------------------------
## 🛠️ Step 2: Build the Automated Security Guard

   1. Inside your new repository, click the Actions tab at the top.
   2. Look for a small link that says: "set up a workflow yourself". Click it.
   3. You will see a text editor with a bunch of text. Select all of it and delete it. Leave the box totally blank.
   4. Copy and paste this exact block below into that empty box:

name: DevSecOps-Scanner
on: [push]
jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Fetch Code
        uses: actions/checkout@v4

      - name: Run Security Scan
        uses: semgrep/semgrep-action@v1
        with:
          config: p/security-audit

------------------------------
## 🛠️ Step 3: Run the Scanner & Get the Dopamine Hit

   1. Click the green Commit changes... button in the top right.
   2. Click the green Commit changes confirmation button.
   3. Immediately click the Actions tab at the top of your screen again.
   4. Click on the running job called "DevSecOps-Scanner" (it will have a yellow spinning circle 🟡).
   5. Click the small box on the left that says security-scan.

------------------------------
## 🛑 Stop here. Look at the screen.
Within 60 seconds, the yellow circle will turn into a Red X (❌).
This means you won.
In DevSecOps, a Red X means your automated scanner successfully caught dangerous security flaws before a hacker could find them.
## 🔍 Read the Results (The Learning Phase)

   1. Click the little drop-down arrow next to "Run Security Scan" in the log window.
   2. Scroll through the colorful text.
   3. Look for bold lines showing Hardcoded Passwords or Injection Flaws. Your scanner is telling you the exact line number where the developer messed up.

------------------------------
## 🚨 Step Away from the Computer!
Your 15 minutes are up. To protect your brain from burnout, shut your laptop right now. Go get a snack, change your environment, and celebrate building your first automated security pipeline.
When you feel like returning, let me know if you want to:

* Learn how to fix one of the flaws to turn the Red X into a Green Checkmark.
* Add a second scanner to look for vulnerable software packages.


