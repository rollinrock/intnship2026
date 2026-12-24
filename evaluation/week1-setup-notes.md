# Week 1 – Environment Setup and Application Testing

## 1. Objective

The objective of Week 1 was to prepare the development environment, install the project dependencies, configure the local language model, and run and test the Intelligent Operations Assistant.

## 2. Development Environment

| Component | Details |
| --- | --- |
| Operating system | Windows 11 |
| Development editor | Visual Studio Code |
| Python | 3.11 (Windows troubleshooting environment) |
| Version control | Git |
| Git branch | `internship` |
| Application framework | Streamlit |
| AI framework | LangChain |
| LLM runtime | Ollama |
| Local model | `qwen3.5:0.8b` |
| Alternative environment prepared | Ubuntu 24.04 LTS (WSL 2) |

## 3. Project Setup

### 3.1. Git branch

I checked that the project was on the internship branch.

```powershell
git switch internship
git branch
```

### 3.2. Python environment

The initial virtual environment used Python 3.14. After encountering compatibility issues, I created a separate environment using Python 3.11.

```powershell
py -0p
py -3.11 -m venv .venv311
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv311\Scripts\Activate.ps1
python --version
python -m pip install -r requirements.txt
```

The separate environment allowed me to troubleshoot dependencies without replacing the original environment.

### 3.3. Ollama and model setup

I checked the installed models, downloaded the required Qwen model, and tested it directly in the terminal.

```powershell
ollama list
ollama pull qwen3.5:0.8b
ollama run qwen3.5:0.8b
```

The model responded successfully to a test question. I used `/bye` to exit the interactive session.

### 3.4. Application launch

During Windows troubleshooting, I launched the Streamlit interface using the Python 3.11 environment and port 8502.

```powershell
.\.venv311\Scripts\python.exe -m streamlit run app.py --server.port 8502 --server.headless true --browser.gatherUsageStats false
```

The interface was accessible at `http://localhost:8502`. This command launched the interface, although the AI agent initially still encountered a dependency error.

## 4. Problems Encountered and Troubleshooting

| Problem | Troubleshooting and outcome |
| --- | --- |
| Virtual environment activation | The Linux `source` command did not work in PowerShell. I used the Windows activation command instead. |
| PowerShell execution policy | Script activation was blocked. A process-level execution policy was used for the terminal session. |
| Slow model download | The download slowed near completion. Restarting the pull command allowed the download to finish. |
| Localhost connection refused | Streamlit was waiting for initial setup input. Headless mode and port 8502 allowed the interface to start. |
| Python compatibility | Python 3.14 produced a LangChain import error. A Python 3.11 environment resolved that initial error. |
| Jiter dependency blocked | Windows Smart App Control blocked the native Jiter library. Reinstalling Jiter did not resolve the block. Ubuntu through WSL 2 was prepared as an alternative environment. |

### 4.1. Jiter investigation

The AI agent initially failed with the following error:

```text
ImportError: DLL load failed while importing jiter:
An Application Control policy has blocked this file.
```

I checked the installed dependencies and reproduced the error independently of Streamlit.

```powershell
python -m pip show jiter openai
python -c "import jiter; print('OK')"
python -m pip uninstall jiter -y
python -m pip install --no-cache-dir jiter==0.21.0
```

The installed versions during troubleshooting were Jiter 0.21.0 and OpenAI SDK 1.109.1. Windows Code Integrity logs indicated an application control restriction. Reinstallation alone did not fix the issue.

### 4.2. Alternative environment

I installed Ubuntu 24.04 LTS using WSL 2 and completed the Linux user account setup.

```powershell
wsl -l -v
wsl --install -d Ubuntu-24.04
wsl -d Ubuntu-24.04
```

Following further troubleshooting, the application was reported to be working successfully. The exact final dependency fix and runtime environment have not yet been documented.

## 5. Application Testing

I tested the application using the following sample question:

> payment-api is down, please analyze the cause.

The application successfully generated a response. A screenshot of the working application was captured as the Week 1 evidence.

**Screenshot:** [week1-app-screenshot.png](week1-app-screenshot.png)

## 6. Week 1 Deliverables

| Deliverable | Status |
| --- | --- |
| Development environment setup | Completed |
| Local model installation and testing | Completed |
| Application launch and sample question | Completed |
| `evaluation/week1-app-screenshot.png` | Captured |
| `evaluation/week1-setup-notes.md` | Prepared |

## 7. Conclusion

During Week 1, I prepared the development environment, installed the required dependencies, configured the local AI model, and tested the application. The setup process helped me understand Python version compatibility, virtual environments, dependency management, and local AI model integration. The successful application test provides a foundation for the next stage of the internship.
