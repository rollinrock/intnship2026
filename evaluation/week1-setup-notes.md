# Week 1 – Environment Setup and First Run

## 1. Student Information

- Name: Imane Bouraq
- Program: AI Ops Assistant Internship
- Week: 1
- Date: 25/12/2026

## 2. Objective

The objective of this week was to set up the development
environment, run the AI Ops Assistant locally, and understand
how the AI agent uses diagnostic tools.

## 3. Development Environment

| Software | Version |
|----------|---------|
| Python | 3.13.2 |
| Git | 2.49.0.windows.1 |
| Ollama | 0.40.19 |
| Streamlit | 1.69.0 |
| AI Model | qwen3.5:0.8b |
| IDE | Visual Studio Code |

## 4. Installation and Setup

### 4.1 GitHub repository

I forked `rollinrock/intnship2026` on GitHub to create my own copy,
`imanebouraq/intnship2026`. I kept my existing local clone and renamed
the original remote to `upstream`. I then added my fork as `origin`
so I could push my work to my fork and fetch updates from the original
repository. I continued working on my assigned branch, `intern/bouraq-imane`.

### 4.2 Virtual environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 4.3 Install dependencies

```powershell
python -m pip install -r requirements.txt
```

### 4.4 Download the AI model

```powershell
ollama pull qwen3.5:0.8b
```

### 4.5 Run the application

```powershell
python -m streamlit run app.py
```

## 5. Application Testing

### Question

payment-api is down, please analyze the cause.

### Agent Response

The agent reported that `payment-api` was down and that availability had
dropped to 0%, triggering a P1 alarm. It recommended checking database
health, reviewing the application's connection settings, and monitoring
the logs for further timeouts.

### Tools Called

| Order | Tool Name | Input | Result |
|-------|-----------|-------|--------|
| 1 | `check_service` | `payment-api` | Service down at `10.10.1.21:18080`. Last error was a database connection timeout. |
| 2 | `query_metrics` | `payment-api` | CPU usage reached 91.2%, latency was 3,200 ms, and the error rate was 95.3%. All 50 connections were in use. |
| 3 | `query_alarm` | `payment-api` | The P1 alarm was active. It fired on 2026-06-09 at 14:28:00 and reported 0% availability. |
| 4 | `check_connectivity` | `10.10.1.21:18080` | The host responded to ping, but port `18080` was closed. |

### Root Cause Identified

The agent identified a database connection timeout as the likely cause.
The service recorded this error, and all 50 connections in its pool were
in use. Both findings suggest that requests may have timed out while
waiting for a connection.

The agent also interpreted the closed port as evidence that the database
was unresponsive. The trace shows that it checked the payment API's port
(`18080`). It never checked the database directly, so the reason for the
timeout remains unconfirmed.

## 6. Failure Report

I clicked **Generate Failure Report** and opened `output/report.md` in VS Code.
The report recorded my question, the four tool calls in order, and a preview
of each result. I noticed that some previews cut off mid-line, so I used
the full tool-call trace to check the details.

The report linked the `payment-api` outage to a possible database connection
timeout. It recommended checking database health, reviewing connection
settings, and monitoring the logs for recurring timeouts. The cause still
needs verification because the agent checked only the payment API's port.

## 7. Problems and Solutions

I did not encounter any problems while completing this task.

## 8. Screenshot

![AI Ops Assistant](week1-app-screenshot.png)

## 9. What I Learned

The AI agent interprets the user's question, selects
diagnostic tools, retrieves information from mock data,
and analyzes the evidence to identify a likely root cause.
