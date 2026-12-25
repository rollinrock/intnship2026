
# Week 1 – Environment Setup and Application Execution

## 1. Objective

The objective of Week 1 was to configure the development environment, run the existing AI Ops Assistant application locally, and verify its basic functionality.

## 2. Development Environment

| Component | Version |
|---|---|
| Operating System | Windows |
| Code Editor | Visual Studio Code |
| Python | 3.13.1 |
| Git | 2.54.0 |
| Ollama | 0.30.8 |
| Streamlit | 1.69.0 |
| AI Model | Qwen3.5:0.8b |
| Git Branch | internship |

## 3. Setup Procedure

### Repository configuration

The project was cloned from GitHub. I switched from the main branch to the internship branch using:

```cmd
git fetch origin
git switch internship
```

### Virtual environment

I created and activated a Python virtual environment:

```cmd
py -3.13 -m venv .venv
.venv\Scripts\activate.bat
```

### Dependency installation

The required Python libraries were installed using:

```cmd
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Ollama configuration

I started the local Ollama server and downloaded the required AI model:

```cmd
ollama serve
ollama pull qwen3.5:0.8b
```

### Application execution

I launched the Streamlit application using:

```cmd
python -m streamlit run app.py
```

The application was accessed at http://localhost:8501.

## 4. Application Testing

I tested the application using the following question:

"payment-api is down, please analyze the cause."

The AI agent executed diagnostic tools to collect service information, performance metrics, alarms, and application logs.

The collected evidence indicated repeated database connection timeouts and an exhausted MySQL connection pool.

I also tested the MySQL service status separately and successfully generated a failure analysis report in output/report.md.

## 5. Problems Encountered and Solutions

| Problem | Solution |
|---|---|
| Ollama server was not running | Started the server using ollama serve |
| Incorrect Git branch | Switched from main to internship |
| Potential Python compatibility issues | Used Python 3.13 instead of 3.14 |
| Slow model and dependency downloads | Allowed the installations to complete |

## 6. Observations

The application successfully generated responses and a Markdown failure report using simulated service data.

However, some inaccuracies were observed in the AI-generated analysis, including incorrect network input formatting and numerical inconsistencies. These could be addressed in future development stages.

## 7. Conclusion

The development environment was successfully configured, and the AI Ops Assistant was launched and tested locally. The initial setup provides a working foundation for the upcoming internship tasks.
