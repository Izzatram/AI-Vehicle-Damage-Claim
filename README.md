# AI Vehicle Damage Claim

An automated, local AI-powered pipeline built with **n8n**, **Ollama**, **Tesseract OCR**, and **Python** to intake, analyze, verify, and generate reports for vehicle damage insurance claims.

---

## 📋 Table of Contents

- [Release Downloads & Installation Order](#release-downloads--installation-order)
- [Setting Up Your Own Dataset & Folder Structure (DIY Guide)](#setting-up-your-own-dataset--folder-structure-diy-guide)
- [Architecture & Workflow Overview](#architecture--workflow-overview)
- [Prerequisites & Software Installation](#prerequisites--software-installation)
- [Environment Variables & Configuration](#environment-variables--configuration)
- [Directory Structure](#directory-structure)
- [Running the Pipeline](#running-the-pipeline)
- [Testing & Verification](#testing--verification)
- [Decision Rules & Rate Card](#decision-rules--rate-card)
- [Path Configuration (Moving Folders / New PC)](#path-configuration-moving-folders--new-pc)
- [Troubleshooting](#troubleshooting)
- [Roadmap & Future Improvements](#roadmap--future-improvements)

---

## 📦 Release Downloads & Installation Order

Download the release assets from the [**Releases**](https://github.com/Izzatram/AI-Vehicle-Damage-Claim/releases) page (and browse scripts in the repository's `scripts/` folder) and set up the components in this order:

1. **Node.js** *(included in `Software.to.Install.rar`)* – Install first so you can run n8n (`npx n8n start`).
2. **Ollama** *(included in `Software.to.Install.rar`)* – Install, keep running in the system tray, and pull the required models (`gemma3:4b` and `llama3.2:3b`).
3. **Python 3** *(included in `Software.to.Install.rar`)* – Install with **Add python.exe to PATH** enabled, then install `pytesseract`, `pillow`, and `fpdf2`.
4. **Tesseract OCR** *(included in `Software.to.Install.rar`)* – Install the OCR engine used to read text from claim form images.
5. **Python & PowerShell Scripts (`ocr_form.py`, `generate_report.py`, `run_all_24.ps1`, `run_claims.ps1`)** – Place these files in `C:\temp\` (`C:\temp\ocr_form.py`, `C:\temp\generate_report.py`, `C:\temp\run_all_24.ps1`, `C:\temp\run_claims.ps1`).
6. **n8n Workflow (`AI_Vehicle_Damage_Claims_Version202610071514.json`)** – Import this JSON into n8n after starting n8n with the required environment variables.
7. **Demo Dashboard (`claims_ai_dashboard_1.html`)** – Open in any browser to submit individual claims, view `claims_log.xlsx`, or test in Demo mode.

> **Company Root Certificate (`corp-root.cer`):** Not bundled in the release for security. If your network re-signs HTTPS traffic (`unable to get local issuer certificate`), export your organization's root certificate to `C:\temp\Certificate\corp-root.cer` and set `NODE_EXTRA_CA_CERTS`.

---

## 🗂️ Setting Up Your Own Dataset & Folder Structure (DIY Guide)

Because datasets are not bundled in this repository, you can populate the pipeline using your own vehicle damage photos or any public dataset (such as Kaggle).

### Step 1: Create the Required Local Folders

Run this in **PowerShell** or **Command Prompt** to create the working and test directories:

```bat
mkdir C:\temp\AI_Damage_Claims\1_input
mkdir C:\temp\AI_Damage_Claims\2_Input_Formatted
mkdir C:\temp\AI_Damage_Claims\3_output
mkdir C:\temp\AI_Damage_Claims\4_Archive
mkdir C:\temp\Certificate
mkdir C:\temp\test_set\1_input\descriptions
mkdir C:\temp\test_set\1_input\images
