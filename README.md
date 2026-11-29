# DenialIQ — Economic-Aware AI Agent

**How to run this project on a brand-new Windows computer (VS Code).**

This project uses **Python 3.12**, a Jupyter notebook, four synthetic healthcare claims CSV files, and the OpenAI API. It compares an economic-only rule, an evidence-aware rule, and a single AI agent. **The financial results are simulated, not actual insurance recoveries.** The source implementation extends [DenialIQ](https://github.com/NudratDS/DenialIQ-Predicting-Healthcare-Claim-Denials-Before-Submission); it is not the original code of the research papers discussed in the report.

## 1. Install the programs (one time only)

On the fresh Windows computer, with internet access:

1. Install **[Python 3.12](https://www.python.org/downloads/)**. If the installer offers **Python Launcher (`py`)**, leave it enabled.
2. Install **[Visual Studio Code](https://code.visualstudio.com/)**.
3. Open VS Code → **Extensions** (four squares on the left). Install **Python** by Microsoft and **Jupyter** by Microsoft.
4. Have a **valid OpenAI API key** ready privately. OpenAI API use may require separate billing/credits; a ChatGPT subscription alone does not cover API calls.

## 2. Download the project from GitHub

1. Open this GitHub repository.
2. Click the green **Code** button → **Download ZIP**.
3. In File Explorer, **Extract All** to a normal folder. **Do not work inside the ZIP.**
4. Open VS Code → **File → Open Folder** → choose the extracted **main DenialIQ folder** (the folder that contains `requirements.txt`). If VS Code asks whether you trust the folder, confirm only if you trust the repository.

The folder **must** contain the following files (spelling matters):

```text
DenialIQ-Predicting-Healthcare-Claim-Denials-Before-Submission-main/
├── DenialIQ_Economic_Agent_PORTABLE_Results.ipynb  <-- RUN THIS NOTEBOOK
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    ├── claims_main.csv
    ├── denial_labels.csv
    ├── train_test_split.csv
    └── payer_rules (1).csv
```

**Important:** `payer_rules (1).csv` includes a space and parentheses. If any of these four CSVs is missing, download the original files from the [DenialIQ Kaggle dataset](https://www.kaggle.com/datasets/nudratabbas/denialiq-120k-medical-claims-x12-denial-codes) and put them **directly inside `data/`**. Do not rename or modify the CSVs.

If older notebooks are also present, **only run `DenialIQ_Economic_Agent_PORTABLE_Results.ipynb`**, the final notebook with Steps 1–20. If you upload the inline-commented version, **rename it to this exact filename before committing it to GitHub**.

## 3. Create a clean Python environment and install dependencies

In VS Code, choose **Terminal → New Terminal**. Select **PowerShell** if necessary. The terminal must be in the same folder as `requirements.txt`.

**Run each command separately, in this order:**

```powershell
py -3.12 --version
```

Expected: `Python 3.12.x`. If the command is not recognized, install Python 3.12 (Step 1) and reopen VS Code.

```powershell
py -3.12 -m venv .venv
```

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

```powershell
.\.venv\Scripts\python.exe -m pip check
```

Expected: `No broken requirements found.`

```powershell
.\.venv\Scripts\python.exe -c "import numpy, pandas, sklearn, xgboost, shap, matplotlib, openai, ipykernel; print('All essential imports successful!')"
```

Expected: `All essential imports successful!`

**Do not copy a `.venv` folder from a Mac or another computer.** The above creates a new Windows environment. The Python packages come from `requirements.txt`; no Kaggle installation is required.

## 4. Check the data files before running

In the **same VS Code PowerShell terminal**, run:

```powershell
Test-Path .\data\claims_main.csv
Test-Path .\data\denial_labels.csv
Test-Path .\data\train_test_split.csv
Test-Path '.\data\payer_rules (1).csv'
```

**All four commands must print `True`.** If any is `False`, check that you extracted the ZIP, opened the correct folder, and placed the original CSV file in `data/`. The notebook loads data relative to the current project folder, so it works on both Windows and Mac when opened correctly.

## 5. Open and run the notebook

1. In the VS Code file sidebar, open **`DenialIQ_Economic_Agent_PORTABLE_Results.ipynb`**.
2. In the notebook's upper-right corner, click **Select Kernel** → **Python Environments** → select the Python environment from the project's `.venv` folder (`.venv\Scripts\python.exe`).
3. Click **Restart** if a previous notebook session is active.
4. **Run the cells from top to bottom**, one cell at a time using its triangle. Start with the preliminary DenialIQ cells, then Steps 1–20. Some XGBoost and SHAP cells may take longer. Continue only after each cell finishes successfully.
5. **Do not click Run All immediately.** Later cells make paid OpenAI API requests, and one cell needs your private key.

### At Step 12: enter the OpenAI API key securely

- Run **Step 12 — Portable OpenAI API Connection**.
- If prompted **`Enter your OpenAI API key (hidden):`**, paste the key into the **hidden input prompt**, **not into Python source code**. Press Enter. The prompt may appear at the top of VS Code; while it is waiting, the cell may look like it is spinning.
- The code makes a small live request to `gpt-4.1-mini`. Look for `API connection successful.`
- **Never show the actual key in a screen recording, terminal, notebook output, or GitHub.** If necessary, pause recording during credential entry. Do not reveal clipboard previews. If a key is exposed, revoke it.
- If it fails, check internet access, that the key is valid, API billing/credits, and model access. A ChatGPT Plus subscription is separate from API billing.

### Finish the experiment

Continue cells **13–20 in order**. Steps **13, 15, and 20** make additional paid model requests; Step 14 defines a function and does not itself call the API. **Step 20 evaluates 12 held-out claims** and may involve multiple model requests per claim.

The notebook saves generated CSV results and a chart in a folder called **`results/`**. The notebook creates that folder automatically. This folder is generated output and is normally excluded from Git by `.gitignore`.

## 6. Check that the run worked

Look for these outputs:

- The synthetic dataset loads (120,000 claims). The train+test development subset contains 101,982 claims, including 28,699 denied claims.
- Steps 13–14: all three tools are called for the example, and the structured agent function is ready.
- **Step 16:** six-claim action comparison and agreement table; CSV files saved.
- **Steps 17–18:** exploratory modeled net recovery, bootstrap, sensitivity results, and conclusions.
- **Step 19:** deterministic baseline evaluation on 4,965 denied validation claims.
- **Step 20:** live LLM comparison on 12 validation claims; final CSV files saved.

Previously observed reference values (for context, **not guaranteed on a new API run**):

| Sample and measure | Economic-only | Evidence-aware | LLM agent |
|---|---:|---:|---:|
| Six claims: modeled expected net recovery | $1,345.91 | $3,616.13 | $3,651.01 |
| 12 held-out claims: modeled expected net recovery | $3,058.29 | $8,156.29 | $8,296.05 |

The six-claim example previously produced **16.7% agreement with economic-only** and **83.3% agreement with evidence-aware rules**. The **actual live LLM decisions may vary**, even if the code and sample are unchanged. The simulation uses hypothetical costs and synthetic probabilities; **it does not demonstrate real-world financial improvement**. If results differ, document them rather than altering the output to match the reference.

## 7. Quick troubleshooting

| Problem | What to do |
|---|---|
| `py -3.12` is unavailable | Install Python 3.12; reopen VS Code and the terminal |
| `No module named ...` in notebook | Check **Select Kernel** points to the project's `.venv`; reinstall `requirements.txt` using the commands above if needed |
| Dataset file not found | Open the extracted repository **root** in VS Code; verify all four `Test-Path` commands say `True` |
| XGBoost native-library error on Windows | Check the exact error; the machine may need the **Microsoft Visual C++ Redistributable** |
| API cell keeps spinning | Look for the hidden key prompt; if not present, inspect the running cell and API connection |
| API authentication/billing error | Check key, network, API credits and model access; never post the secret in a screenshot |
| `results/` is missing | It is created when the later notebook cells execute successfully |

## Attribution and limitations

- Original DenialIQ implementation: https://github.com/NudratDS/DenialIQ-Predicting-Healthcare-Claim-Denials-Before-Submission
- Synthetic dataset: https://www.kaggle.com/datasets/nudratabbas/denialiq-120k-medical-claims-x12-denial-codes
- The LLM agent is an **independent research extension**. The dataset and financial simulator are synthetic; the project does not provide clinical advice, verify actual payer decisions, or demonstrate observed reimbursement gains.
