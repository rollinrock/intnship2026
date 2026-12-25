# Week 1 – Setup Notes

## 1. Environment

| Item | Actual setup |
|---|---|
| Operating system | Windows 11 (64-bit) |
| Terminal | Windows PowerShell |
| Code editor | Visual Studio Code |
| Git | 2.49.0.windows.1 |
| Python used for the project | 3.12.8 |
| Other installed Python version | 3.14.3 |
| Virtual environment used | `.venv312` |
| Ollama | 0.40.25 |
| LLM provider | Ollama |
| Model | `qwen3.5:0.8b` |
| Model size shown by `ollama list` | 1.3 GB |

The repository's `config/llm.yaml` was configured to use the Ollama OpenAI-compatible endpoint `http://localhost:11434/v1`, model `qwen3.5:0.8b`, and temperature `0.6`.

## 2. Setup and run commands

The following are the commands used during setup, in the order relevant to the final working environment. Commands are shown for PowerShell from the repository root.

```powershell
# Check Git
git --version

# Check installed Python versions and paths
py -0p

# Create a virtual environment with Python 3.12
py -3.12 -m venv .venv312

# Activate the Python 3.12 environment
.\.venv312\Scripts\Activate.ps1

# Verify the Python version
python --version

# Upgrade pip
python -m pip install --upgrade pip

# Install project dependencies
pip install -r requirements.txt

# Install Pillow separately after the initial dependency-resolution error
python -m pip install pillow

# Check Ollama version
ollama --version

# Download the model configured in config/llm.yaml
ollama pull qwen3.5:0.8b

# Confirm that the model is installed
ollama list

# Start the application
streamlit run app.py
```

The active environment used to run the application was `.venv312`, and `python --version` returned `Python 3.12.8`.

## 3. Problems encountered and solutions

### Problem 1: Streamlit failed under Python 3.14

The first attempt to run the application used the original `.venv`, which was using Python 3.14.3. Streamlit stopped during imports with:

```text
TypeError: 'function' object is not subscriptable
```

The traceback occurred while importing LangChain. The installed package versions included LangChain 0.3.30, langchain-core 0.3.86, and Pydantic 2.14.4.

**Solution:** Checked the Python versions installed on the computer with `py -0p`. Python 3.12 was available, and the project README recommended Python 3.12. Created a separate environment with `py -3.12 -m venv .venv312`, activated it, and verified Python 3.12.8. The original `.venv` was left unchanged.

### Problem 2: Pip reported a dependency-resolution error mentioning Pillow

During the first dependency installation attempt, pip reported `ResolutionImpossible` and mentioned that no matching Pillow distribution was available.

**Troubleshooting:** Tested Pillow separately with:

```powershell
python -m pip install pillow
```

Pillow 13.0.0 installed successfully for Python 3.12 on Windows. Then reran the requirements installation with verbose output:

```powershell
python -m pip install -r requirements.txt -v
```

The requirements installation completed successfully.

### Problem 3: Virtual-environment files appeared as thousands of changes in VS Code

Because `.venv312` was created inside the repository, VS Code's Source Control initially detected its files as untracked changes.

**Solution:** Added the virtual environments and Python cache files to `.gitignore`:

```gitignore
# Python virtual environments
.venv/
.venv312/

# Python cache
__pycache__/
*.py[cod]
```

The `.venv312` environment was kept locally and should not be committed to Git.

## 4. Application test

Started the application using:

```powershell
streamlit run app.py
```

The Streamlit application opened successfully in the browser.

Submitted the required test question:

> payment-api is down, please analyze the cause.

The generated failure report identified the service as down and recorded these findings:

- Service: `payment-api`
- Host: `10.10.1.21`
- Port: `18080`
- Last reported error: database connection timeout
- Alarm severity: P1; alarm status: firing
- Connectivity check: ping succeeded, but port `18080` was closed
- Metrics included CPU usage of 91.2%, memory usage of 83.5%, and latency of 3200 ms

The agent's likely-cause explanation was that port `18080` on `10.10.1.21` was closed. This is the agent's diagnosis based on the available tool results, not an independently verified infrastructure fix.

## 5. Agent tools and call order

The generated report recorded the following tool-call order:

1. `check_service` – checked the service status and returned the host, port, and last error.
2. `query_metrics` – retrieved CPU, memory, disk I/O, network, and latency metrics.
3. `query_alarm` – retrieved the active P1 availability alarm.
4. `check_connectivity` – checked connectivity to `10.10.1.21:18080`; ping succeeded while the port was closed.

`search_log` was not listed among the tools called in this run.

**One-sentence explanation:** The AI operations agent interprets the incident question, calls diagnostic tools to gather service, metrics, alarm, and connectivity evidence, and uses those results to produce a failure analysis report.

## 6. Generated report and screenshot

- Generated report: `output/report.md`
- Required application screenshot location: `evaluation/week1-app-screenshot.png`