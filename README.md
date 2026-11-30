# AI Mock Interviewer

An adaptive AI-powered mock interview platform exploring **prompt engineering, rubric-based evaluation, and multi-turn question generation** to improve the quality and consistency of AI-driven interview practice.

Practice interviews, receive AI-generated feedback, and improve your interview performance through structured evaluation.

## Application Screenshots

![Screenshot Description](assets/screenshots/homepage.png)

## Project Overview

AI Mock Interviewer is an AI-powered application designed to simulate interview experiences and evaluate how different prompt strategies influence the quality of generated questions and feedback.

The project combines an interactive interview workflow with iterative prompt engineering and structured evaluation to explore more effective AI-driven interview practice.

## Key Features

- **Interactive Mock Interviews:** Practice interviews based on selected interview types and target roles.
- **Multiple Prompt Versions:** Compare V1 (Baseline), V2 (Rubric-based), and V3 (Adaptive) prompt strategies.
- **Multi-turn Question Generation:** Generate contextual questions throughout an interview.
- **AI-powered Feedback:** Receive feedback on interview responses.
- **Structured Evaluation:** Assess AI-generated outputs using predefined evaluation criteria.
- **Experiment Tracking:** Record and compare results across prompt versions.

## Key Objectives

- Develop an AI-assisted mock interview experience.
- Experiment with baseline and improved prompt versions.
- Generate contextual interview questions across multiple turns.
- Evaluate AI responses using a structured scoring rubric.
- Compare prompt performance through recorded experiments.

## Project Structure

```text
ai-mock-interviewer/
│
├── assets/
│   └── screenshots/
│       ├── homepage.png 
├── docs/
│   ├── experiment_analysis
│   ├── project_plan.md
│   └── prompt_sheet
│
├── evaluation/
│   ├── evaluation_results
│   ├── experiment_log
│   ├── raw_outputs.csv
│   ├── rubric.md
│   └── run_evaluation.py
│
├── prompts/
│   ├── baseline_v1.txt
│   ├── improved_v2.txt
│   └── improved_v3.txt
│
├── submission/
│
├── tests/
│   ├── evaluation_cases.md
│   ├── evaluation_rubric
│   └── test_table_v3.md
│
├── .env.example
├── .gitignore
├── app.py
├── README.md
└── requirements.txt
```

## Prompt Engineering Experiments

The project follows an iterative prompt improvement approach.

| Version | Strategy | Description |
|---|---|---|
| V1 | Baseline | Initial prompt for interview question generation and feedback |
| V2 | Rubric-based | Uses structured evaluation criteria to guide responses |
| V3 | Adaptive | Refines the prompt strategy to support more contextual interview interactions |

These versions provide a foundation for experimenting with and comparing AI-generated outputs.

## Evaluation Framework

A structured evaluation process is included to analyze prompt performance.

Key components:

- **Evaluation Rubric:** Defines criteria for assessing generated responses.
- **Evaluation Cases:** Provides structured test scenarios.
- **Raw Outputs:** Stores experiment outputs.
- **Experiment Logs:** Records experimental observations.
- **Evaluation Results:** Supports comparison of prompt versions.

## Technology Stack

- Python
- Streamlit
- Groq API
- Large Language Models (LLMs)
- Prompt Engineering
- CSV-based Experiment Tracking
- Git and GitHub

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/subhamk6613-spec/ai-mock-interviewer.git
```

### 2. Navigate to the project

```bash
cd ai-mock-interviewer
```

### 3. Create a virtual environment

```bash
python3 -m venv venv
```

Activate it:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file using the example:

```bash
cp .env.example .env
```

Add your Groq API credentials and a currently supported Groq model:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_supported_model_id
```

Get your API key from [Groq Console](https://console.groq.com/keys).

**Important:** Never commit your `.env` file or expose your API key publicly.

### 6. Run the application

```bash
python3 -m streamlit run app.py
```

The application will open in your browser.

## Project Outcomes

This project explores:

- How prompt structure influences AI-generated responses.
- How iterative prompt refinement can improve output quality.
- How rubric-based evaluation supports systematic comparison.
- How multi-turn question generation can support adaptive interview practice.
- How LLM-powered applications can be designed for practical learning experiences.

## Future Improvements

- Add more interview domains and difficulty levels.
- Improve contextual follow-up question generation.
- Expand evaluation datasets and test scenarios.
- Introduce more detailed performance analytics.
- Enhance feedback personalization.

## Author

**Subham Kumar**

B.Tech Computer Science Engineering  
Bennett University

GitHub: [@subhamk6613-spec](https://github.com/subhamk6613-spec)

---

Built as an exploration of practical AI engineering, prompt optimization, and systematic evaluation of generative AI systems.

[def]: assets/screenshots/homepage.png