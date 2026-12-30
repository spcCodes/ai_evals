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

## Repo layout

```
module1_dataset/   notebooks
data/              CSV datasets (ergo_eval.csv)
images/            images used in notebooks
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
```

Then open the notebook:

```bash
jupyter notebook module1_dataset/dataset_creation.ipynb
```

Note: the notebook creates datasets in your LangSmith account. Creating a dataset whose name already exists fails, so delete it in the UI first if you want to re-run from scratch.
