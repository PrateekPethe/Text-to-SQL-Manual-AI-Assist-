# Text-to-SQL-Manual-AI-Assist
Mini natural-language interface for PostgreSQL. Additional query by LLM when a prompt is vague (like *"last month's best customer"*), it asks a quick follow-up question instead of guessing and running the wrong SQL.

[[https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)]
[[https://img.shields.io/badge/PostgreSQL-DB-4169E1?style=flat&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-DB-4169E1?style=flat&logo=postgresql&logoColor=white)]
[[https://img.shields.io/badge/Pydantic-v2-E92063?style=flat&logo=pydantic&logoColor=white](https://img.shields.io/badge/Pydantic-v2-E92063?style=flat&logo=pydantic&logoColor=white)]
[[https://img.shields.io/badge/LLM_API-Gemini_OpenAI_Groq-4285F4?style=flat](https://img.shields.io/badge/LLM_API-Gemini_OpenAI_Groq-4285F4?style=flat)]

## Stack

Python, PostgreSQL (using `psycopg`), Pydantic, and a free-tier LLM API (Gemini for now).

## Setup

```bash
git clone https://github.com/PrateekPethe/Text-to-SQL-Manual-AI-Assist-.git
cd Text-to-SQL-Manual-AI-Assist-
pip install psycopg[binary] pydantic python-dotenv google-genai
createdb text_to_sql_demo
psql -d text_to_sql_demo -f schema.sql
```

Add a `.env` file with `DATABASE_URL` and `YOUR_LLM_API_KEY`, then run:

```bash
python cli.py
```

## Files

- `schema.sql` — sample tables and seed data
- `db.py` — schema loader + read-only Postgres runner
- `models.py` — Pydantic output schemas
- `engine.py` — ambiguity check and SQL generation
- `cli.py` — terminal loop for testing
- `eval.py` / `eval_dataset.json` — accuracy benchmark

## Evaluation

Compares direct Text-to-SQL against the clarification flow on a mix of clear and ambiguous prompts.

| Mode | Accuracy |
| :--- | :---: |
| Without clarification | — |
| With clarification | — |

## Plan

- [ ] Write `schema.sql` with realistic edge cases (dates, order statuses, revenue columns)
- [ ] Add schema extractor and read-only query runner in `db.py`
- [ ] Define Pydantic schemas in `models.py`
- [ ] Build ambiguity check + SQL generator in `engine.py`
- [ ] Wire up `cli.py` for manual testing
- [ ] Build `eval.py` and compare accuracy with vs. without clarification
