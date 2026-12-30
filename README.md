# Amar Passport — Multi-Agent AI Readiness Assistant

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![CrewAI](https://img.shields.io/badge/CrewAI-C2410C?style=flat-square) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Bilingual NLP](https://img.shields.io/badge/Bilingual%20NLP-0F766E?style=flat-square)

A CrewAI portfolio prototype that turns a structured applicant profile into an English and Bangla passport-readiness report using multiple specialized agents and local sample data.

> **Educational demonstration only.** The included policy and fee values are assignment-provided samples, not independently verified current official requirements. Do not use this prototype to make actual application or payment decisions.

## Engineering highlights

- Three specialized agents with sequential task context: policy, fee estimation and document organization.
- Validated CLI inputs, conditional eligibility flags and bilingual report generation.
- Local JSON grounding and deterministic fallback when CrewAI execution fails.
- Inspect the [orchestration](main.py), [agent definitions](agents/), [task definitions](tasks/) and [sample rule data](config/passport_data.json).

**Status:** Local course project; no production deployment or live policy verification claimed.

## Features

- **Policy Guardian:** Evaluates age-based passport validity and identification requirements.
- **Fee Calculator:** Estimates passport fees using a local JSON database and the policy decision.
- **Document Architect:** Generates a personalized document checklist.
- **Error Handling:** Flags conflicting requests, such as a 15-year-old requesting a 10-year passport.
- **Local Fallback:** Generates a report from local data when AI execution fails.
- **Bilingual Output:** Provides an English Markdown table and a Bangla summary.

## Technologies Used

- Python 3.13
- CrewAI
- Google Gemini API
- JSON
- python-dotenv

## Project Workflow

The system follows a **sequential multi-agent workflow**. Each task uses the relevant outputs from preceding tasks through CrewAI task context.

```mermaid
flowchart TD
    A["Applicant Profile"] --> B["Policy Guardian"]
    B --> C["Eligibility and Identification Decision"]
    C --> D["Fee Calculator"]
    D --> E["Fee Estimate"]
    E --> F["Document Architect"]
    C -. "Policy Task Context" .-> F
    F --> G["Final Report Task"]
    G --> H["English Markdown Table"]
    H --> I["Bangla Summary"]

    J[("Local JSON Database")] --> B
    J --> D
    J --> F

    G -. "Crew Execution Failure" .-> K["Local Fallback Report"]
    J -. "Fallback Data" .-> K
```

### Workflow Steps

1. **Input Collection:** Collect the applicant's age, profession, passport page count, requested validity, delivery type, location, and document details.
2. **Policy Guardian:** Evaluates age-based eligibility, permitted validity, and identification requirements.
3. **Fee Calculator:** Receives the Policy Guardian's Task output as context and estimates the fee using the local JSON database.
4. **Document Architect:** Receives both the Policy Guardian's and Fee Calculator's Task outputs as context and prepares a personalized checklist.
5. **Final Report:** The final Task uses the previous Task outputs to generate an English Markdown table followed by a Bangla summary.
6. **Local Fallback:** If CrewAI execution raises an exception, the program generates a report directly from local database data.

## Project Structure

```text
Build-Amar-Passport-AI-Agent-with-CrewAI/
├── agents/
│   ├── policy_guardian.py
│   ├── fee_calculator.py
│   └── document_architect.py
├── tasks/
│   ├── policy_task.py
│   ├── fee_task.py
│   └── document_task.py
├── config/
│   ├── llm.py
│   └── passport_data.json
├── tools/
├── main.py
├── .env                  # local only; ignored by Git
├── .gitignore
└── README.md
```

## Setup

Clone the repository and use a compatible Python environment (developed with Python 3.13):

```bash
git clone https://github.com/sadihammad219-crypto/Build-Amar-Passport-AI-Agent-with-CrewAI.git
cd Build-Amar-Passport-AI-Agent-with-CrewAI
python -m venv .venv
source .venv/bin/activate
python -m pip install "crewai[google-genai]" python-dotenv
```

On Windows PowerShell use `.\.venv\Scripts\Activate.ps1` to activate the environment.

Configure the local `.env` file:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
MODEL=gemini/gemini-3.8-flash
```

Keep your API key private and never upload `.env` to GitHub. `MODEL` must identify a provider model available to your own API account; adjust the value if the default configured in `config/llm.py` is unavailable.

## Run the Project

```bash
python main.py
```

Enter the applicant's details when prompted. The system runs the agents sequentially and generates the readiness report.

## Example Use Cases

- Checking a minor's requested passport validity.
- Estimating fees by page count, validity, and delivery speed.
- Preparing a personalized document checklist.
- Generating a fallback report when AI execution fails.

## Important Notice

The fee and policy values in `config/passport_data.json` are assignment-provided sample data. Verify them against current official Bangladesh Department of Immigration and Passports (DIP) guidance before practical use.

## Disclaimer

This prototype demonstrates AI-assisted report generation from local sample rules. It does not verify current official requirements or process a real application. Use synthetic example profiles and consult the official Bangladesh e-Passport Portal for practical requirements.

---

**Hammad Sadi** · [GitHub portfolio](https://github.com/sadihammad219-crypto) · [LinkedIn](https://www.linkedin.com/in/hammad-sadi-7a44993ba/)
