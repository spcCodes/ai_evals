# ai_evals

Code and notebooks for learning how to evaluate AI applications, using [LangSmith](https://smith.langchain.com/).

## Modules

### Module 1: Building evaluation datasets (`module1_dataset/dataset_creation.ipynb`)

Builds a QA evaluation dataset about Amazon's [Ergo announcement](https://www.aboutamazon.com/amazon-ergo) in three ways:

| Part | Approach | LangSmith dataset |
|------|----------|-------------------|
| 1 | **Manual**: hand-written question/answer pairs, saved to `data/ergo_eval.csv` and uploaded with the SDK (or the UI's CSV import) | `Amazon_Ergo` |
| 2 | **Production logs**: a QA bot answers user questions about the blog post and every call is traced; the logged chat-format examples are flattened into question/answer pairs | `Amazon_ergo_Production_Logs` -> `Amazon_Ergo_QA_from_logs` |
| 3 | **Synthetic**: an LLM generates QA pairs from the blog post across categories (factual, numeric, comparison, multi-hop, unanswerable), which are reviewed by hand before upload | `Amazon_Ergo_Synthetic` |

Reference answers from logs and synthetic generation are model outputs, so check them against the source before using them as ground truth.

### Module 2: Evaluators (`module2_evaluators/evaluators.ipynb`)

Scores Ergo question-answering apps against the `Amazon_Ergo` dataset from Module 1. Each app puts the announcement page text in the prompt and answers in 2-3 sentences.

| Part | What it does |
|------|--------------|
| 1 | **Built-in evaluator**: the `openevals` correctness prompt, judged by `gpt-6.1-sol`, scores the `gpt-6.1-terra` app |
| 2 | **Custom evaluator**: `number_match`, a deterministic check (no LLM) for the fraction of the reference answer's numbers that appear in the app's answer |
| 3 | **Model comparison**: `qwen/qwen3.8-27b` and `openai/gpt-oss-120b` on [Groq](https://console.groq.com/), scored with both evaluators, one LangSmith experiment per model |

Run Module 1 Part 1 first, since this module needs the `Amazon_Ergo` dataset. Running the experiments calls paid APIs.

### Module 3: Prompt Playground and summary evaluators (`module3_prompt_playground/prompt_playground.ipynb`)

Grades whether a retrieved hotel policy excerpt is relevant to a guest's question (`yes` / `no`). The 20 labelled examples are based on `data/Hotel_policies.pdf` and uploaded as the `Relevance_grading` dataset.

| Part | What it does |
|------|--------------|
| 1 | **Playground evaluations**: run the grader prompt from the notebook against the dataset in the LangSmith Prompt Playground and compare models |
| 2 | **Attached evaluator**: `rg_evaluator`, an LLM judge set up on the dataset in the UI, records `grader_match` (does the grader's answer match the label?) on every new experiment |
| 3 | **Summary evaluators**: `claude-haiku-5-5` and `gpt-6.1-terra` graders run from the SDK, scored per example (`correct`) and per experiment (accuracy, precision, recall, F1) |

Parts 1 and 2 are set up in the LangSmith UI; the notebook records the prompts and settings to use. The graders in Part 3 use a more lenient prompt than the Playground one, so compare their scores with each other rather than with the Playground runs.

## Repo layout

```
module1_dataset/      dataset creation notebook
module2_evaluators/   evaluators notebook
module3_prompt_playground/  prompt playground notebook
data/                 ergo_eval.csv, Hotel_policies.pdf
images/               images used in notebooks
```

## Setup

Requires Python 3.13+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
source .venv/bin/activate
```

Create a `.env` file in the repo root (it is gitignored):

```
LANGSMITH_API_KEY=...
LANGSMITH_TRACING=true
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...     # Module 3, Part 3
GROQ_API_KEY=...          # Module 2, Part 3
```

Then open a notebook:

```bash
jupyter notebook module1_dataset/dataset_creation.ipynb
jupyter notebook module2_evaluators/evaluators.ipynb
jupyter notebook module3_prompt_playground/prompt_playground.ipynb
```

Note: the Module 1 and Module 3 notebooks create datasets in your LangSmith account. Creating a dataset whose name already exists fails, so delete it in the UI first if you want to re-run from scratch.
