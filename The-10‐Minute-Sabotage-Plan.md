Let’s break things on purpose! Breaking things deliberately is exactly how the best security engineers build deep intuition without triggering burnout. It triggers a fun, risk-free dopamine loop.
We are going to add Trivy (a container vulnerability scanner) and force it to fail by intentionally pulling down an old, heavily vulnerable version of Linux (Ubuntu 14.04 from over a decade ago).

------------------------------
## ⏱️ The 10-Minute Sabotage Plan

[ Step 1: Create Broken Dockerfile ] ──► [ Step 2: Inject Trivy ] ──► [ Step 3: Enjoy the Chaos ]

------------------------------
## 🛠️ Step 1: Create the "Broken" Docker File
We need to create a text file that tells the cloud to build a dangerously outdated server container.

   1. Click the Code tab at the top-left of your GitHub page.
   2. Click the Add file drop-down button (near the top right) and select Create new file.
   3. In the filename box, type exactly: Dockerfile
   4. Paste this incredibly insecure, broken configuration inside the editor:

`# Pulling an ancient, insecure operating system from 2014 FROM ubuntu:14.04
# Run an update but don't patch anything RUN apt-get update
# Put a flag here just for funCMD ["echo", "This container is a security nightmare!"]`

   1. Click the green Commit changes... button, then click Commit changes to save it.

------------------------------
## 🛠️ Step 2: Upgrade Your Pipeline with Trivy
Now we need to tell our automated guard rails to look at this container and scan it.

   1. Go to your files and click on the .github/workflows folder, then click on your main.yml (or DevSecOps-Scanner file).
   2. Click the Pencil Icon (✏️) to edit it.
   3. Replace the entire file with this updated blueprint that includes Trivy:

`name: DevSecOps-Scanner
on: [push]
jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Fetch Code
        uses: actions/checkout@v4

      - name: Run Code Scan (Semgrep)
        uses: semgrep/semgrep-action@v1
        with:
          config: p/security-audit

      - name: Run Container Scan (Trivy)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'ubuntu:14.04'
          format: 'table'
          exit-code: '1' # This forces the pipeline to FAIL if bugs are found!
          severity: 'CRITICAL,HIGH'`

------------------------------
## 🛠️ Step 3: Enjoy the Beautiful Chaos 💥

   1. Click the green Commit changes... button, and confirm it.
   2. Head straight to your Actions tab and watch the workflow run.

Because Ubuntu 14.04 is ancient, Trivy is going to hit a massive wall of hundreds of unpatched Critical exploits (like Heartbleed or Shellshock).
The pipeline will violently turn Red X (❌).
## 🔍 Read the Damage

   1. Open the security-scan logs.
   2. Expand the Run Container Scan (Trivy) section.
   3. You will see a massive visual table showing CVE numbers (Common Vulnerabilities and Exposures), total vulnerability counts, and severity ratings.

You broke it perfectly! You successfully simulated an engineer trying to deploy unpatched legacy infrastructure, and your automated defense stopped them dead in their tracks.

------------------------------
## 🚨 Step Away from the Tools!
You engineered the sabotage, updated the architecture, and analyzed the failure._ Close the laptop lid right now and give your brain a break!

Next up!

* Fix the Dockerfile to instantly patch hundreds of bugs with just one word change.
* Learn how to read a CVE number without getting overwhelmed by the text.
 

