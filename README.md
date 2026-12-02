# AI Vehicle Damage Claim 
An automated, local AI-powered pipeline built with **n8n**, **Ollama**, **Tesseract OCR**, and **Python** to intake, analyze, verify, and generate reports for vehicle damage insurance claims.

## 📋 Table of Contents

- [Release Downloads & Installation Order](#-release-downloads--installation-order)
- [Architecture & Workflow](#-architecture--workflow)
- [Prerequisites & Installation](#-prerequisites--installation)
- [Configuration & Environment Setup](#-configuration--environment-setup)
- [Directory Structure](#-directory-structure)
- [Running the Pipeline](#-running-the-pipeline)
- [Testing & Verification](#-testing--verification)
- [Testing with a Kaggle Dataset](#-testing-with-a-kaggle-dataset)
- [Decision Logic & Rate Card](#-decision-logic--rate-card)
- [Porting to Another Machine](#-porting-to-another-machine)
- [Project Status & Roadmap](#-project-status--roadmap)
- [Troubleshooting](#-troubleshooting)

## 📦 Release Downloads & Installation Order

Check the repository's **Releases** section for `Software to Install.rar` and the exported n8n workflow file (`AI_Vehicle_Damage_Claims_Version202610071514.json`).

Extract `Software to Install.rar` and install the required components in this order before running the pipeline:

1. **Node.js** – Install first so you can run n8n (`npx n8n start`).
2. **Ollama** – Install and keep running in the system tray, then pull the required models (`gemma3:4b` and `llama3.2:3b`).
3. **Python 3** – Install and tick **Add python.exe to PATH**, then install the required packages (`pytesseract`, `pillow`, `fpdf2`).
4. **Tesseract OCR** – Install the OCR engine used to read text from claim form images.
5. **n8n Workflow (`AI_Vehicle_Damage_Claims_Version202610071514.json`)** – Import this workflow JSON into n8n after starting n8n with the required environment variables.

## 🔄 Architecture & Workflow

The pipeline processes a claim form image (`description_image`) and a damage photograph (`damage_image`) through a 12-step automated workflow:

1. **Intake (`Webhook`)**: Receives a `POST` request with the form and damage images (via `curl`, batch script, or the web dashboard).
2. **Preparation (`Prep Images`)**: Generates a unique claim ID (`RC-yyyymmdd-hhmmss`), converts images to Base64, and resolves folder paths.
3. **Raw Archiving (`Save Form Input` / `Save Image Input`)**: Saves original copies to `1_input/<claim_no>/`.
4. **Form Extraction (`OCR Form`)**: Executes a Python + Tesseract OCR script to extract the claimed item, description, and damage type using whole-word keyword matching and negation filtering.
5. **Visual Inspection (`Analyze Damage`)**: Calls Ollama (`gemma3:4b`) to inspect the damage photo and return structured JSON (`item_type`, `damage_visible`, `damage_type`, `location`, `severity`, `photo_quality`).
6. **Cross-Verification (`Compare`)**: Calls Ollama (`llama3.2:3b` at temperature `0`) to answer three boolean checks: `item_match`, `damage_type_match`, and `location_match`.
7. **Deterministic Scoring (`Parse Verdict`)**: Calculates confidence score, verdict, human-readable reasoning, and estimated payout in code.
8. **Routing (`Switch` & `Edit Fields`)**: Routes claims into `AUTO_APPROVE`, `MANUAL_REVIEW`, or `REJECT`.
9. **Output Archiving**: Writes `debug.json` and copies source images into `3_output/<year>/<month>/<claim_no>/`.
10. **PDF Generation (`Generate Report`)**: Executes a Python script (`fpdf2`) to generate a 1-page summary `report.pdf`.
11. **Database Logging (`Log Claim`)**: Appends decision fields to the n8n internal Data Table (`claims_log`).
12. **Response & Export**: Returns the JSON result to the caller and rebuilds `3_output/claims_log.xlsx`.

## 🛠 Prerequisites & Installation

Install the following software on Windows before starting:

| Software | Purpose | Version / Notes | Download |
| :--- | :--- | :--- | :--- |
| **Node.js** | Runtime for n8n | Install first | [nodejs.org](https://nodejs.org/) |
| **n8n** | Workflow automation engine | Built-in nodes only (no community nodes required) | `npm install n8n` / [n8n.io](https://n8n.io/) |
| **Ollama** | Local LLM & VLM inference | Tested on `v0.34.4` (must be running in system tray) | [ollama.com/download](https://ollama.com/download) |
| **Python 3** | OCR & PDF generation scripts | Check **"Add python.exe to PATH"** during install | [python.org](https://www.python.org/downloads/windows/) |
| **Tesseract OCR** | Text extraction from claim forms | Tested on `v5.5.3` | [UB-Mannheim Wiki](https://github.com/UB-Mannheim/tesseract/wiki) |
| **Microsoft Excel** | Viewing `claims_log.xlsx` | *Must remain closed during pipeline runs to prevent file locks* | Microsoft Office |

### 1. Pull Required AI Models

Run the following commands in your terminal to download the models locally:

```bash
ollama pull gemma3:4b
ollama pull llama3.2:3b
```

> **Note:** `gemma3:4b` is used for photo analysis. `llama3.2-vision` is not used due to `mllama` architecture compatibility issues on CPU setups.

### 2. Install Python Dependencies

```bash
pip install pytesseract pillow fpdf2
```

*(Tested versions: `pytesseract 0.3.13`, `pillow 12.3.0`)*

### 3. Corporate Network SSL Certificate (If Applicable)

If operating behind a corporate proxy that re-signs HTTPS traffic:

1. Open Windows Certificate Manager (`certmgr.msc`).
2. Navigate to **Trusted Root Certification Authorities** and export your corporate root CA (e.g., `TPGPWAD01-CA`) as `C:\temp\corp-root.cer`.

## ⚙️ Configuration & Environment Setup

### Environment Variables

n8n requires specific environment variables to execute local Python scripts, read/write to the project folder, and trust corporate certificates.

Set them permanently via **Command Prompt (CMD)**:

```cmd
setx NODE_FUNCTION_ALLOW_BUILTIN "fs, child_process"
setx N8N_RESTRICT_FILE_ACCESS_TO "C:\temp\AI_Damage_Claims"
setx NODE_EXTRA_CA_CERTS "C:\temp\corp-root.cer"
```

*(Restart all terminal windows after running `setx` for changes to take effect.)*

| Variable | Purpose |
| :--- | :--- |
| `NODE_FUNCTION_ALLOW_BUILTIN` | Allows n8n Code nodes to use `fs` and `child_process` to invoke Python. |
| `N8N_RESTRICT_FILE_ACCESS_TO` | Whitelists the claim storage directory for file read/write nodes. |
| `NODE_EXTRA_CA_CERTS` | Prevents `unable to get local issuer certificate` errors behind corporate proxies. |

### n8n Node Configuration

- **Built-in Nodes Used:** `Webhook`, `Code`, `HTTP Request`, `Read/Write Files from Disk`, `Convert to File (XLSX)`, `Data table`, `Switch`, `Edit Fields (Set)`, `Respond to Webhook`.
- **Webhook Node:**
  - **HTTP Method:** `POST`
  - **Path:** `refund-claim`
  - **Respond:** `Using Respond to Webhook Node`
  - **Options > Allowed Origins (CORS):** `*` (required for the HTML demo dashboard).
- **Reliability Settings:**
  - Ollama `HTTP Request` nodes: **Retry On Fail** enabled (`3` tries, `5000ms` wait).
  - Non-critical output nodes (`debug.json`, file copies, PDF generation) are configured to continue on error so partial failures do not lose claim intake data.

## 📂 Directory Structure

```text
C:\temp\
├── AI_Damage_Claims\                 # Main n8n whitelisted workspace
│   ├── 1_input\<claim_no>\           # Raw form.png and photo.jpg per claim
│   ├── 2_Input_Formatted\            # Reserved for future preprocessing
│   ├── 3_output\
│   │   ├── claims_log.xlsx           # Master Excel log (auto-rebuilt from Data Table)
│   │   └── <year>\<month>\<claim_no>\
│   │       ├── report.pdf            # Generated 1-page claim summary
│   │       ├── debug.json            # Raw OCR, LLM outputs, and step flags
│   │       ├── form.png              # Archived claim form
│   │       └── photo.jpg             # Archived damage photo
│   └── 4_Archive\                    # Reserved for Stage 2 folder watcher
├── test_set\
│   ├── 1_input\
│   │   ├── descriptions\             # Test forms (T01_form.png ... T24_form.png)
│   │   └── images\                   # Test photos (T01_photo.jpg ... T24_photo.jpg)
│   ├── test_key.csv                  # Expected ground-truth outcomes
│   └── results_<date>.csv            # Batch run outputs
├── ocr_form.py                       # Tesseract OCR extraction script
├── generate_report.py                # fpdf2 PDF report generator
├── run_all_24.ps1                    # PowerShell batch test runner
├── clear_old_data.ps1                # Cleanup utility for output folders & CSVs
├── claims_ai_dashboard.html          # Browser-based demo & test UI
└── corp-root.cer                     # Corporate SSL root certificate
```

## 🚀 Running the Pipeline

### 1. Start Ollama

Launch the Ollama desktop application and verify the icon appears in the Windows system tray. Models load automatically into memory on the first request.

### 2. Start n8n

In Command Prompt (CMD):

```cmd
npx n8n start
```

Wait for `Editor is now accessible via http://localhost:5678`. Ensure your workflow toggle is set to **Published** to activate the production webhook (`/webhook/refund-claim`).

### 3. Open the Demo Dashboard

Double-click `claims_ai_dashboard.html` to open it in your browser.

- Ensure the **Pipeline URL** in settings points to `http://localhost:5678/webhook/refund-claim`.
- Toggle **Demo mode** if testing the UI without n8n running.
- *Note: The dashboard loads SheetJS (`xlsx`) via `cdn.jsdelivr.net` and requires internet access to render `claims_log.xlsx`.*

### 4. Run Batch Tests (24 Claims)

Ensure `claims_log.xlsx` is closed, keep the PC awake/plugged in, and run via PowerShell:

```powershell
# Run all 24 test claims
powershell -ExecutionPolicy Bypass -File C:\temp\run_all_24.ps1

# Run specific claims only
powershell -ExecutionPolicy Bypass -File C:\temp\run_all_24.ps1 -Only T01,T02,T03

# Resume from a specific claim index
powershell -ExecutionPolicy Bypass -File C:\temp\run_all_24.ps1 -Start 10
```

*The batch runner automatically aborts after 3 consecutive errors and outputs the index to resume from.*

### 5. Reset / Clear Test Data

Because `claims_log.xlsx` is automatically regenerated from the n8n Data Table on every run, deleting the Excel file alone will not clear historical records:

1. In n8n, open **Data tables > `claims_log`** and delete all rows.
2. Run the cleanup script and type `YES` when prompted:

   ```powershell
   powershell -ExecutionPolicy Bypass -File C:\temp\clear_old_data.ps1
   ```

## 🧪 Testing & Verification

### Verify Service Health

```cmd
# Check Ollama (Expected: "Ollama is running")
curl.exe http://localhost:11434

# Check n8n (Expected: "200")
curl.exe -s -o NUL -w "%{http_code}\n" http://localhost:5678/healthz
```

### Test Individual Components

```cmd
# 1. Test OCR Script
python C:\temp\ocr_form.py "C:\temp\test_set\1_input\descriptions\T12_form.png"

# 2. Test Vision Model
ollama run gemma3:4b "say hello"

# 3. Test PDF Generation
python C:\temp\generate_report.py C:\temp\test_report_data.json "C:\temp\test_set\1_input\descriptions\T12_form.png" "C:\temp\test_set\1_input\images\T12_photo.jpg" "C:\temp\test_report.pdf"
```

### Send a Single End-to-End Test Claim

> **Tip:** Each claim takes ~3–5 minutes on CPU. To watch execution live on the n8n canvas, click **Execute workflow** and change the URL path below to `/webhook-test/refund-claim`.

```cmd
curl.exe -X POST http://localhost:5678/webhook/refund-claim -F "description_image=@C:\temp\test_set\1_input\descriptions\T12_form.png" -F "damage_image=@C:\temp\test_set\1_input\images\T12_photo.jpg"
```

## 📊 Testing with a Kaggle Dataset

To run your own or third-party vehicle damage claims from Kaggle through this workflow:

1. **Download & Extract Locally:** Install the Kaggle CLI (`pip install kaggle`), configure your Kaggle credentials, and download a dataset into a local folder:

   ```bash
   kaggle datasets download -d <owner>/<dataset-name> -p C:\temp\kaggle_claims --unzip
   ```

2. **Prepare Image Pairs (`description_image` & `damage_image`):**
   - If the dataset already includes claim form images and damage photos, pair each form image (`description_image`) with its matching damage photo (`damage_image`).
   - If the dataset only provides damage photos and CSV/text labels, render the claimed item and description text into a form image (`.png`/`.jpg`) so Tesseract OCR can read it, then pair it with the corresponding damage photo.
3. **Submit Claims to n8n:** With n8n running and the workflow **Published** (and Ollama running), send each pair to `/webhook/refund-claim` using `curl.exe` or a custom loop script while keeping `claims_log.xlsx` closed:

   ```cmd
   curl.exe -X POST http://localhost:5678/webhook/refund-claim ^
     -F "description_image=@C:\temp\kaggle_claims\form_01.png" ^
     -F "damage_image=@C:\temp\kaggle_claims\damage_01.jpg"
   ```

## ⚖️ Decision Logic & Rate Card

### Verification Rules

- **OCR Extraction:** Parses only the customer's written description (ignoring form checkboxes). Maps synonyms (e.g., *crumpled/buckled* $\rightarrow$ `dent`, *shattered/smashed* $\rightarrow$ `crack`), strips negations (e.g., *"not cracked"*), and enforces whole-word matching so words like *"molding"* do not falsely trigger *"ding"*.
- **Photo Analysis:** Evaluates left/right orientation from the **driver's seat perspective** rather than the camera angle.
- **Comparison:** Adjacent panels on the same side count as a location match; differing levels of detail are tolerated, while distinct damage types (`dent` vs. `scratch`) fail the check.

### Verdict Matrix

| Checks Passed | Confidence | Verdict | Review Status | Payout |
| :--- | :--- | :--- | :--- | :--- |
| **3 of 3** (Item, Damage, Location) | `95%` | `AUTO_APPROVE` | `PENDING` | Rate Card Amount |
| **2 of 3** (Item matches; Damage or Location differs) | `60%` | `MANUAL_REVIEW` | `PENDING` | RM 0 |
| **0–1 of 3** (Item mismatch, e.g., non-vehicle object) | `10%–30%` | `REJECT` | `REJECTED` | RM 0 |
| *Pipeline / Node Failure* | `N/A` | `MANUAL_REVIEW` | `PIPELINE_ERROR` | RM 0 |

### Placeholder Repair Rate Card (RM)

*Payouts are only calculated for `AUTO_APPROVE` claims. Replace these placeholder values with production repair schedules before live deployment.*

| Damage Type | Minor (RM) | Moderate (RM) | Severe (RM) |
| :--- | :--- | :--- | :--- |
| `dent` | 400 | 1,200 | 3,000 |
| `scratch` | 200 | 600 | 1,500 |
| `crack` | 500 | 1,800 | 4,500 |
| `stain` | 100 | 300 | 800 |
| `tear` | 300 | 900 | 2,200 |
| `missing_part` | 600 | 2,000 | 5,000 |
| `other` | 500 | 1,500 | 4,000 |

## 💻 Porting to Another Machine

If moving this project to a new directory or Windows PC (note that default Python/Tesseract paths contain the Windows username):

1. Reinstall all prerequisites and export the corporate SSL certificate (`corp-root.cer`).
2. Update the hardcoded paths in the following locations (always use forward slashes `/` inside n8n expressions):
   - **Environment Variable:** `N8N_RESTRICT_FILE_ACCESS_TO` and `NODE_EXTRA_CA_CERTS`
   - **n8n `Prep Images` (Code node):** `const root = 'C:/temp/AI_Damage_Claims'`
   - **n8n `OCR Form` (Code node):** `python.exe` path, `ocr_form.py` path, and `ocr_tmp_` path
   - **n8n `Generate Report` (Code node):** `python.exe` path and `generate_report.py` path
   - **n8n `Write xlsx` node:** File path to `claims_log.xlsx`
   - **`ocr_form.py`:** `pytesseract.pytesseract.tesseract_cmd` path
   - **`run_all_24.ps1` & `clear_old_data.ps1`:** `$Base`, `$root`, and `$testSet` variables
3. Save and **Publish** the n8n workflow, then restart n8n.

## 🗺 Project Status & Roadmap

### Completed Stages

- ✅ **Observability:** Full audit trail via `debug.json`, `claims_log.xlsx`, and 1-page PDF summaries.
- ✅ **Stage 1 (Reliability & Graceful Degradation):** Automated retries, error isolation, and separate `PIPELINE_ERROR` flagging.
- ✅ **Stage 3 (Dashboard v1):** Interactive HTML dashboard with live claim submission and demo mode.

### Upcoming Improvements

- 🔄 **Stage 4 (Accuracy Tuning):** Re-running the 24-claim benchmark with updated OCR keyword filters and stricter comparison prompts; building an automated accuracy scoring script against `test_key.csv`.
- ⏳ **Stage 2 (Automated Folder Watcher):** Implementing file-pairing, duplicate claim detection, and automatic archiving in `4_Archive/`.
- 🧠 **Specialized Vision Model:** Replacing general VLM inspection (`gemma3:4b`) with a fine-tuned YOLO / Roboflow vehicle damage detection model.
- 🔒 **Production Hardening:** Adding Webhook Header Auth, restricting CORS origins, moving customer PII (name/phone) into the core workflow, and decoupling Excel exports from live runs to prevent `EBUSY` locks.

## 🔧 Troubleshooting

| Symptom / Error | Cause | Resolution |
| :--- | :--- | :--- |
| `Module fs / child_process is disallowed` | Environment variable missing in active shell | Set `NODE_FUNCTION_ALLOW_BUILTIN=fs, child_process` and restart n8n. |
| `Access to the file is not allowed` | Workspace path not whitelisted | Set `N8N_RESTRICT_FILE_ACCESS_TO=C:\temp\AI_Damage_Claims` and restart n8n. |
| `ModuleNotFoundError: pytesseract` | n8n is invoking a different Python binary | Specify the full path to `python.exe` inside the `OCR Form` and `Generate Report` nodes. |
| `unknown model architecture mllama` | `llama3.2-vision` unsupported on current setup | Use `gemma3:4b` in the `Analyze Damage` HTTP Request node. |
| `404 webhook not registered` | Workflow is unpublished or wrong URL used | Publish the workflow for `/webhook/refund-claim`, or click **Execute workflow** for `/webhook-test/refund-claim`. |
| `EBUSY: resource busy or locked` | `claims_log.xlsx` is open in Microsoft Excel | Close Excel before running claims. |
| `Field is undefined` after file node | `Read/Write Files` overwrites item JSON | Reference upstream data explicitly using `$('Parse Verdict').item.json.field_name`. |
| `unable to get local issuer certificate` | Corporate HTTPS inspection | Export `corp-root.cer` and set `NODE_EXTRA_CA_CERTS`. Background telemetry warnings in console can be safely ignored if the editor loads. |
| Dashboard cannot reach n8n | n8n stopped, unpublished, or CORS blocked | Verify n8n is running, workflow is Published, and Webhook CORS is set to `*`. |
