# Week 1 | Local setup and incident analysis

## Sample run

> payment-api is down, please analyze the cause.

**Diagnosis**

The agent linked the `payment-api` outage to a 30-second database connection timeout and recommended checking MySQL logs, resource usage and connection settings before considering a restart.

![Streamlit displays the payment-api failure summary and the five tools used](week1-app-screenshot.png)

### Tool calls in execution order

The five tools in the app's **Tools Used** list match the order recorded in section 3 of `output/report.md`.

| Step | Tool | Input | What it returned |
| ---: | --- | --- | --- |
| 1 | `check_service` | `payment-api` | The service was down. Its last error was a database connection timeout. |
| 2 | `search_log` | `timeout` | The application log recorded a 30-second timeout and retry 1 of 3. |
| 3 | `query_metrics` | `payment-api` | CPU usage was 91.2%, memory usage was 83.5%, and p99 latency was 8.5 seconds. |
| 4 | `query_alarm` | `payment-api` | A P1 alert was firing. Availability had fallen to 0%. |
| 5 | `check_connectivity` | `10.10.1.21:18080` | The host responded to ping, but the service port was closed. |

**What I could verify**

The application log confirms the timeout. The connectivity check targeted port 18080 on `payment-api`, so it cannot tell us whether MySQL was reachable. To investigate further, I would compare the log entry for request `req-d1e499` with database activity around 14:16:47 on 9 June 2026.

## Failure report

I clicked **Generate Failure Report** and opened **View Failure Report**. The app saved the report to `output/report.md` on 24 December 2026 at 15:43:38. The report recommended monitoring CPU and memory for 15 minutes, watching for another alert and checking connectivity to the API port.

## Local environment

| Component | Details |
| --- | --- |
| OS and shell | Windows 10 Pro x64, build 19045.6456, PowerShell |
| Repository | `rollinrock/intnship2026`, branch `internship` |
| Python | 3.11.9 in `.venv311` |
| Application | Streamlit 1.69.0 and LangChain |
| Local model | Ollama 0.40.25 running `qwen3.5:0.8b` |
| Project files | `requirements.txt` for dependencies and `config/llm.yaml` for the model |
| Local URL during this run | `http://localhost:8502` |

## Reproducing the run

For a fresh checkout, use a GitHub fork that includes the `internship` branch. Start PowerShell in the folder where you want to keep the clone.

```powershell
$fork = Read-Host "GitHub fork HTTPS URL"
git clone --branch internship $fork intnship2026-fork
Set-Location .\intnship2026-fork
git branch --show-current
```

From the repository root, create a separate Python 3.11 environment. Run pip and Streamlit with the same interpreter.

```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\python.exe --version
.\.venv311\Scripts\python.exe -m pip install -r requirements.txt
.\.venv311\Scripts\python.exe -m streamlit version
ollama --version
ollama pull qwen3.5:0.8b
ollama run qwen3.5:0.8b "Hello"
$env:NO_PROXY = "localhost,127.0.0.1,::1"
.\.venv311\Scripts\python.exe -m streamlit run app.py
```

Open the URL Streamlit prints in the terminal. Submit the sample question above. After the agent responds, select **Generate Failure Report**. In a second PowerShell terminal, read the saved file from the project folder.

```powershell
Get-Content .\output\report.md -Encoding UTF8
```

## Problems and fixes

| Problem | What helped |
| --- | --- |
| Git timed out while connecting to GitHub on port 443. | I checked the proxy configured in Windows. For my local proxy, the per-command Git option was `-c http.proxy=http://localhost:15236`. |
| PowerShell could not run `source .venv/bin/activate`. | On Windows, calling the Python executable in the environment's `Scripts` directory avoids the activation step. |
| LangChain raised `TypeError: 'function' object is not subscriptable` during import. | The original `.venv` used Python 3.14.3. The launcher could not find 3.12, so I switched to `.venv311` and verified that it ran Python 3.11.9. |
| Streamlit loaded, but the agent returned HTTP 503. | Ollama answered a direct test. The `NO_PROXY` setting above keeps local requests off the proxy. A later run produced the report, though the exact cause of the earlier 503 remained unclear. |
