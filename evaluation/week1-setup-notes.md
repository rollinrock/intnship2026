&#x20;Week 1 – Environment Setup and Baseline Verification



&#x20;1. Development Environment



\- Operating System: Windows 11 Pro, Version 24H2

\- OS Build: 26100.9711

\- Python: 3.12.10

\- Git: 2.52.0.windows.1

\- Ollama: 0.40.26

\- pip: 26.3.1

\- Streamlit: 1.69.0

\- LLM Model: qwen3.5:0.8b

\- Virtual Environment: .venv

\- Working Branch: week1-setup



&#x20;2. Environment Setup



The internship repository was successfully forked and cloned from GitHub. A new working branch named `week1-setup` was created from the assigned intern branch.



Python 3.12 was installed and used to create a virtual environment. All required dependencies listed in `requirements.txt` were successfully installed.



Ollama was configured to run the local language model `qwen3.5:0.8b`.



The Streamlit application was successfully launched at `http://localhost:8501`.



&#x20;3. Problems Encountered and Solutions



&#x20;GitHub Connection Failure



The initial repository cloning attempts failed due to network connectivity issues. The problem was resolved by configuring Git to use the local proxy.



&#x20;Python Compatibility



Python 3.14 was initially installed. Python 3.12 was selected to reduce potential compatibility issues with the project dependencies.



&#x20;LLM Connection Error



The application initially returned HTTP error 503 during agent execution.



The Ollama service, installed model, and LLM configuration were checked. A direct model test confirmed that Ollama was functioning correctly. Subsequent application testing successfully completed agent execution.



&#x20;4. Baseline Functional Testing



The following diagnostic tools were successfully called during testing:



\- check\_service

\- search\_log

\- query\_metrics

\- query\_alarm

\- check\_connectivity



Test question:



"payment-api is down, please analyze the cause."



The agent successfully collected diagnostic information, analyzed the service failure, and generated a structured response containing key evidence, a likely root cause, recommended actions, and follow-up checks.



&#x20;5. Failure Report Generation



The failure report was successfully generated through the Streamlit interface and saved to:



`output/report.md`



The generated file was verified using PowerShell.



&#x20;6. Observations and Limitations



\- The local model can successfully execute diagnostic tool calls.

\- Complex diagnostic questions may require longer processing times.

\- Log search results depend on the selected keywords.

\- The suspected database connection pool exhaustion requires additional verification.

\- The generated report contains some truncated evidence previews.



&#x20;7. Conclusion



The development environment was successfully configured, and baseline application functionality was verified.



The application can execute diagnostic tools, analyze service failures, and generate Markdown failure reports. The environment is ready for further development and evaluation.

