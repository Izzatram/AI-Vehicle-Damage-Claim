# AI Vehicle Damage Claim

An end-to-end, local AI-powered vehicle damage claim verification and reporting pipeline built with **n8n**, **Ollama**, **Tesseract OCR**, and **Python**. It receives a claim form image and a vehicle damage photo via a webhook, extracts claim details via OCR, analyzes visible damage with a vision model, compares claimed vs. observed findings using a deterministic rule engine, calculates repair costs from a rate card, generates a PDF report and debug log, and updates an Excel claims log and interactive HTML dashboard.

---

## 📋 Table of Contents

- [Release Downloads & Installation Order](#release-downloads--installation-order)
- [Setting Up Your Own Dataset & Folder Structure (DIY Guide)](#setting-up-your-own-dataset--folder-structure-diy-guide)
- [Architecture & End-to-End Workflow](#architecture--end-to-end-workflow)
- [Prerequisites & Software Installation](#prerequisites--software-installation)
- [Environment Variables & Configuration](#environment-variables--configuration)
- [Directory Structure](#directory-structure)
- [Running the Pipeline](#running-the-pipeline)
- [Testing & Verification](#testing--verification)
- [Decision Rules, Confidence Scoring & Rate Card](#decision-rules-confidence-scoring--rate-card)
- [Path Configuration (Moving Folders / New PC)](#path-configuration-moving-folders--new-pc)
- [Troubleshooting](#troubleshooting)
- [Roadmap & Future Improvements](#roadmap--future-improvements)

---

## 📦 Release Downloads & Installation Order

Download the assets from the [**Releases**](https://github.com/Izzatram/AI-Vehicle-Damage-Claim/releases) page (and inspect scripts in the repository's `Script/` or `n8n_workflow/` folders). Install and configure everything in this exact order:

1. **Node.js** *(from `Software to Install.rar`)* – Install first so you can run n8n (`npx n8n start`).
2. **Ollama** *(from `Software to Install.rar`)* – Install and keep running in the system tray, then pull the required models:
   - `ollama pull gemma3:4b` (vision model for inspecting damage photos)
   - `ollama pull llama3.2:3b` (language model for structured match comparisons)
3. **Python 3** *(from `Software to Install.rar`)* – Install and check **Add python.exe to PATH**, then install the required Python packages:
   - `pip install pytesseract pillow fpdf2`
4. **Tesseract OCR** *(from `Software to Install.rar`)* – Install the OCR engine used to extract text from claim form images.
5. **Python & PowerShell Scripts (`ocr_form.py`, `generate_report.py`, `run_all_24.ps1`, `run_claims.ps1`)** – Place these files in `C:\temp\` (`C:\temp\ocr_form.py`, `C:\temp\generate_report.py`, `C:\temp\run_all_24.ps1`, `C:\temp\run_claims.ps1`).
6. **n8n Workflow (`AI_Vehicle_Damage_Claims_Version202610071514.json`)** – Import this workflow JSON into n8n after starting n8n with the required environment variables.
7. **Demo Dashboard (`claims_ai_dashboard_1.html`)** – Open directly in any web browser to submit claims, load `claims_log.xlsx`, or test in Demo mode.

> **Company Root Certificate (`corp-root.cer`):** Not included in the public release for security. If your network re-signs HTTPS traffic and throws certificate errors (`unable to get local issuer certificate`), export your organization's root certificate to `C:\temp\Certificate\corp-root.cer` and set `NODE_EXTRA_CA_CERTS`.

---

## 🗂️ Setting Up Your Own Dataset & Folder Structure (DIY Guide)

Raw datasets are intentionally excluded from this repository so you can test with your own vehicle photos or any public dataset (such as Kaggle).

### Step 1: Create the Required Local Folders

Run this in **PowerShell** or **Command Prompt** to create the pipeline and test directories:

```bat
mkdir C:\temp\AI_Damage_Claims\1_input
mkdir C:\temp\AI_Damage_Claims\2_Input_Formatted
mkdir C:\temp\AI_Damage_Claims\3_output
mkdir C:\temp\AI_Damage_Claims\4_Archive
mkdir C:\temp\Certificate
mkdir C:\temp\test_set\1_input\descriptions
mkdir C:\temp\test_set\1_input\images
```

### Step 2: Download a Dataset from Kaggle (Optional)

```bash
pip install kaggle
kaggle datasets download -d <owner>/<dataset-name> -p C:\temp\kaggle_raw --unzip
```

### Step 3: Prepare and Name Your Claim Pairs

Each test claim consists of a claim form image and a matching damage photo sharing a claim ID (such as `T01`, `T02`, ..., `T24`):

| File Type | Save Folder | Naming Convention | Example |
| :--- | :--- | :--- | :--- |
| **Claim Form Image** | `C:\temp\test_set\1_input\descriptions\` | `<ID>_form.png` | `T01_form.png` |
| **Damage Photo** | `C:\temp\test_set\1_input\images\` | `<ID>_photo.jpg` | `T01_photo.jpg` |
| **Ground-Truth Key** | `C:\temp\test_set\` | `test_key.csv` | `C:\temp\test_set\test_key.csv` |

> **Tip for Photo-Only Kaggle Datasets:** If your dataset only contains vehicle damage photos and CSV/text labels, render a clean `.png` claim form image for each item containing the claimed vehicle/part and damage description (for example, `Item: Front Bumper` and `Description: Noticeable dent on left side`) so Tesseract OCR can read it reliably.

### Step 4: Create `test_key.csv` for Batch Evaluation

The batch runners (`run_all_24.ps1` and `run_claims.ps1`) read `C:\temp\test_set\test_key.csv` to submit pairs and score each result (`OK`, `CAUTIOUS`, `WRONG`, `ERROR`, `NO_VERDICT_IN_RESPONSE`):

```csv
claim_id,expected_result,original_form,original_photo
T01,MATCH,T01_form.png,T01_photo.jpg
T02,MISMATCH,T02_form.png,T02_photo.jpg
```

- `claim_id`: Matches `<ID>` in `<ID>_form.png` and `<ID>_photo.jpg`.
- `expected_result`: Use `MATCH` (expected `AUTO_APPROVE`) or `MISMATCH` (expected `MANUAL_REVIEW`).

---

## 🔄 Architecture & End-to-End Workflow

1. **Webhook Intake (`POST /webhook/refund-claim`)** – Accepts multipart form data containing `description_image` (claim form) and `damage_image` (damage photo), plus optional metadata (`client_name`, `client_phone`, `claim_ref`) from `claims_ai_dashboard_1.html`, `curl.exe`, or PowerShell batch scripts.
2. **Prep Images (Code Node)** – Generates a claim number (`RC-yyyymmdd-hhmmss`), converts uploaded images to Base64, and sets base paths under `C:/temp/AI_Damage_Claims`.
3. **Save Input Files** – Writes `form.png` and `photo.jpg` under `C:\temp\AI_Damage_Claims\1_input\<claim_no>\`.
4. **OCR Form (`ocr_form.py` + Tesseract)** – Extracts the claimed item/vehicle and customer damage description using whole-word matching and negation filtering (ignoring negated terms such as `"no dent"` or `"not cracked"`) across damage categories (`crack`, `dent`, `scratch`, `stain`, `tear`, `missing_part`).
5. **Analyze Damage (`Ollama` – `gemma3:4b`)** – Evaluates the damage photo and returns structured JSON covering `item_type`, `damage_visible`, `damage_type`, `location`, `severity`, and `photo_quality` (using driver-seat left/right orientation).
6. **Compare (`Ollama` – `llama3.2:3b`, `temperature: 0`)** – Compares OCR-extracted claim details against vision model observations and returns `item_match`, `damage_type_match`, and `location_match` (`true`/`false`).
7. **Parse Verdict (Code Node)** – Applies deterministic business rules (rather than relying on LLM prose) to compute confidence, final verdict, reason, and repair price from the rate card.
8. **Routing (Switch Node)** – Routes claims into `AUTO_APPROVE`, `MANUAL_REVIEW`, or `REJECT` paths.
9. **Archive & PDF Report (`generate_report.py`)** – Saves `debug.json`, copies input images, and generates a summary `report.pdf` in `3_output\<year>\<month>\<claim_no>\`.
10. **Log, Respond & Export (`claims_log.xlsx`)** – Appends the record to the n8n `claims_log` Data table, sends the JSON response via `Respond to Webhook`, and regenerates `3_output\claims_log.xlsx`.

---

## 🛠️ Prerequisites & Software Installation

| Component | Role | Setup Notes |
| :--- | :--- | :--- |
| **Node.js** | Runtime for n8n | Install from `nodejs.org` or `Software to Install.rar` |
| **n8n** | Workflow orchestration | Started via `npx n8n start` |
| **Ollama** | Local LLM server | Keep running in system tray (`http://localhost:11434`) |
| **Models** | `gemma3:4b` & `llama3.2:3b` | Pull via `ollama pull gemma3:4b` and `ollama pull llama3.2:3b` |
| **Python 3** | Executes `ocr_form.py` & `generate_report.py` | Enable **Add python.exe to PATH** during installation |
| **Python Packages** | `pytesseract`, `pillow`, `fpdf2` | Install via `pip install pytesseract pillow fpdf2` |
| **Tesseract OCR** | Form text recognition | Default install path: `C:\Users\<username>\AppData\Local\Tesseract-OCR\tesseract.exe` |
| **Excel** | Inspecting `claims_log.xlsx` | **Close Excel** before running claims so the file is not locked |

### n8n Webhook & Node Notes
- Uses built-in n8n nodes only (`Webhook`, `Code`, `HTTP Request`, `Read/Write Files from Disk`, `Convert to File (XLSX)`, `Data table`, `Switch`, `Edit Fields (Set)`, `Respond to Webhook`).
- Configure the **Webhook** node with Method `POST`, Path `refund-claim`, Respond `Using Respond to Webhook Node`, and **Options > Allowed Origins (CORS)** set to `*` when calling from `claims_ai_dashboard_1.html`.

---

## ⚙️ Environment Variables & Configuration

Set these environment variables before starting n8n:

| Variable | Value | Purpose |
| :--- | :--- | :--- |
| `NODE_FUNCTION_ALLOW_BUILTIN` | `fs,child_process` | Allows n8n Code nodes to access files and run Python scripts |
| `N8N_RESTRICT_FILE_ACCESS_TO` | `C:\temp\AI_Damage_Claims` | Restricts n8n file operations to the project directory |
| `NODE_EXTRA_CA_CERTS` | `C:\temp\Certificate\corp-root.cer` | Trusts corporate proxy root certificates when needed |

### Set Permanently in Command Prompt
Run once, close open terminals, and start a fresh Command Prompt:

```bat
setx NODE_FUNCTION_ALLOW_BUILTIN "fs,child_process"
setx N8N_RESTRICT_FILE_ACCESS_TO "C:\temp\AI_Damage_Claims"
setx NODE_EXTRA_CA_CERTS "C:\temp\Certificate\corp-root.cer"
```

---

## 📁 Directory Structure

```text
C:\temp\
├── AI_Damage_Claims\
│   ├── 1_input\<claim_no>\               # Saved form.png and photo.jpg per claim
│   ├── 2_Input_Formatted\                # Reserved for preprocessing
│   ├── 3_output\
│   │   ├── claims_log.xlsx               # Auto-rebuilt from n8n Data table
│   │   └── <year>\<month>\<claim_no>\    # report.pdf, debug.json, and images
│   └── 4_Archive\                        # Reserved for future batch/watcher stage
├── Certificate\
│   └── corp-root.cer                     # Optional company root certificate
├── test_set\
│   ├── 1_input\descriptions\             # <ID>_form.png files
│   ├── 1_input\images\                   # <ID>_photo.jpg files
│   ├── test_key.csv                      # Expected outcomes (MATCH / MISMATCH)
│   └── results_<timestamp>.csv           # Batch run evaluation logs
├── ocr_form.py                           # Tesseract form OCR script
├── generate_report.py                    # PDF report generator (fpdf2)
├── run_all_24.ps1                        # Batch runner with preflight, ETA & resume
└── run_claims.ps1                        # Lightweight sequential batch runner
```

---

## 🚀 Running the Pipeline

### 1. Start Ollama and n8n
1. Launch **Ollama** and verify it is running in the system tray.
2. In **Command Prompt**, set the environment variables and start n8n:

```bat
set NODE_FUNCTION_ALLOW_BUILTIN=fs,child_process
set N8N_RESTRICT_FILE_ACCESS_TO=C:\temp\AI_Damage_Claims
set NODE_EXTRA_CA_CERTS=C:\temp\Certificate\corp-root.cer
npx n8n start
```

3. Open `http://localhost:5678`, ensure the workflow is **Published**, and keep `claims_log.xlsx` closed.

### 2. Run a Single Claim via CLI

```bat
curl.exe -X POST http://localhost:5678/webhook/refund-claim -F "description_image=@C:\temp\test_set\1_input\descriptions\T12_form.png" -F "damage_image=@C:\temp\test_set\1_input\images\T12_photo.jpg"
```

> **Performance Note:** On CPU-only setups, a single claim typically takes around **3–5 minutes**. Use `/webhook/refund-claim` when the workflow is **Published**, or `/webhook-test/refund-claim` after clicking **Execute workflow** in the editor.

### 3. Run Batch Claims via PowerShell

```powershell
# Run all claims in test_key.csv (includes preflight checks and auto-abort on repeated errors)
powershell -ExecutionPolicy Bypass -File C:\temp\run_all_24.ps1

# Run only selected claim IDs
powershell -ExecutionPolicy Bypass -File C:\temp\run_all_24.ps1 -Only T01,T02,T12

# Resume starting from the Nth claim
powershell -ExecutionPolicy Bypass -File C:\temp\run_all_24.ps1 -Start 10
```

### 4. Use the HTML Dashboard (`claims_ai_dashboard_1.html`)
Open `claims_ai_dashboard_1.html` in a browser to:
- Load `claims_log.xlsx` or sample claims on the **Dashboard** tab and inspect verdict breakdowns, damage types, confidence buckets, and per-row AI reasoning.
- Test live claims against `http://localhost:5678/webhook/refund-claim` (or toggle **Demo mode** when testing offline) on the **Add / Test Claim** tab.

### 5. Resetting Test Data
1. In n8n, open **Data tables > claims_log** and delete all rows (deleting `claims_log.xlsx` on disk alone will not clear old rows because n8n rebuilds the workbook from the Data table).
2. Remove old test folders/files inside `C:\temp\AI_Damage_Claims\1_input\`, `C:\temp\AI_Damage_Claims\3_output\`, and `C:\temp\test_set\results_*.csv`.

---

## 🧪 Testing & Verification

Run these checks to confirm your environment is ready before running batch claims:

```powershell
python --version
pip show pytesseract pillow fpdf2
ollama --version
ollama list

curl.exe http://localhost:11434
curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:5678/healthz

python C:\temp\ocr_form.py "C:\temp\test_set\1_input\descriptions\T12_form.png"
ollama run gemma3:4b "say hello"
```

---

## ⚖️ Decision Rules, Confidence Scoring & Rate Card

### Decision Matrix

| Match Checks (`item`, `damage_type`, `location`) | Confidence | Verdict | `review_status` | Price | Outcome |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **3 of 3** match | `95%` | `AUTO_APPROVE` | `PENDING` | Rate card amount | Auto-approved |
| **2 of 3** match (item matches; 1 attribute differs) | `60%` | `MANUAL_REVIEW` | `PENDING` | `RM 0` | Sent to manual review |
| **1 of 3** match (item matches; 2 attributes differ) | `30%` | `MANUAL_REVIEW` | `PENDING` | `RM 0` | Sent to manual review |
| **0 of 3** / item mismatch | `10%` | `REJECT` | `REJECTED` | `RM 0` | Rejected |
| Step error (OCR / Ollama / execution error) | — | `MANUAL_REVIEW` | `PIPELINE_ERROR` | `RM 0` | Flagged for technical review |

### Repair Rate Card (Placeholder Amounts in RM)
Applied when `verdict` is `AUTO_APPROVE`:

| Damage Type | Minor (RM) | Moderate (RM) | Severe (RM) |
| :--- | :---: | :---: | :---: |
| `dent` | 400 | 1,200 | 3,000 |
| `scratch` | 200 | 600 | 1,500 |
| `crack` | 500 | 1,800 | 4,500 |
| `stain` | 100 | 300 | 800 |
| `tear` | 300 | 900 | 2,200 |
| `missing_part` | 600 | 2,000 | 5,000 |
| *Other* | 500 | 1,500 | 4,000 |

---

## 🔧 Path Configuration (Moving Folders / New PC)

If you move directories or set up on another machine, update these paths (using forward slashes `C:/temp/...` inside n8n nodes):

| Component / Node | Setting / Field | Default Value |
| :--- | :--- | :--- |
| **Prep Images** (n8n Code node) | `const root` | `'C:/temp/AI_Damage_Claims'` |
| **Write xlsx** (n8n File node) | File Path | `C:/temp/AI_Damage_Claims/3_output/claims_log.xlsx` |
| **OCR Form** (n8n Code node) | Python & script paths | `python.exe`, `C:/temp/ocr_form.py`, `C:/temp/ocr_tmp_` |
| **Generate Report** (n8n Code node) | Python & script paths | `python.exe`, `C:/temp/generate_report.py` |
| `ocr_form.py` | `tesseract_cmd` | `C:\Users\<username>\AppData\Local\Tesseract-OCR\tesseract.exe` |
| `run_all_24.ps1` / `run_claims.ps1` | `$Base`, `$N8n`, `$Ollama` | `C:\temp\test_set`, `http://localhost:5678`, `http://localhost:11434` |
| `claims_ai_dashboard_1.html` | Settings > Pipeline URL | `http://localhost:5678/webhook/refund-claim` |

---

## 🩺 Troubleshooting

| Issue / Error | Likely Cause | Resolution |
| :--- | :--- | :--- |
| `Module fs / child_process is disallowed` | Missing `NODE_FUNCTION_ALLOW_BUILTIN` | Set `NODE_FUNCTION_ALLOW_BUILTIN=fs,child_process` and restart n8n |
| `Access to the file is not allowed` | Missing `N8N_RESTRICT_FILE_ACCESS_TO` | Set `N8N_RESTRICT_FILE_ACCESS_TO=C:\temp\AI_Damage_Claims` and restart n8n |
| `ModuleNotFoundError: pytesseract` | Wrong Python interpreter invoked by n8n | Point **OCR Form** and **Generate Report** to the exact `python.exe` path |
| `unknown model architecture mllama` | `llama3.2-vision` unsupported on CPU setup | Use `gemma3:4b` for vision inspection |
| `404 webhook not registered` | Workflow unpublished or wrong endpoint | Publish workflow for `/webhook/refund-claim`, or run manually for `/webhook-test/refund-claim` |
| `EBUSY: resource busy or locked` | `claims_log.xlsx` is open in Excel | Close Excel before running claims |
| `unable to get local issuer certificate` | Corporate HTTPS proxy SSL inspection | Export `corp-root.cer` and set `NODE_EXTRA_CA_CERTS` |
| Deleted Excel rows reappear | n8n rebuilds `.xlsx` from Data table | Delete rows in **n8n > Data tables > claims_log** |
| Dashboard fails to connect | n8n stopped, unpublished, or CORS blocked | Check n8n status, Published state, and Webhook CORS `*` (or use **Demo mode**) |

---

## 🗺️ Roadmap & Future Improvements

- [ ] Replace general vision LLM analysis with a specialized vehicle damage detection model.
- [ ] Add automated accuracy metrics comparing `results_*.csv` against `test_key.csv`.
- [ ] Store client name, phone number, and external claim ID in `claims_log` and PDF reports.
- [ ] Add automated folder-watcher ingestion (`4_Archive`) with file-pairing and deduplication checks.
- [ ] Enable webhook header authentication and tighten CORS origins for production deployments.
- [ ] Add notifications for claims routed to `MANUAL_REVIEW` or `PIPELINE_ERROR`.
