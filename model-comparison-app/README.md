# Model migration test

Compares `gpt-4o-mini` / `gpt-4o` with `gpt-6-luna` at each reasoning effort. `gpt-6.1-terra` is the judge.

| File | Purpose |
|---|---|
| `app.py` | Web app: load config, type model names, run tests, see the dashboard |
| `eval_core.py` | Test data, pipelines and scoring (generated from the notebook) |
| `model_migration_case_study.ipynb` | The same tests as a notebook, with explanations |
| `config.example.json` | Shape of your `config.json` |

## Run on your computer (Python 3.10+)

    pip install -r requirements.txt
    streamlit run app.py

## Deploy from GitHub

1. Create a repository (private is recommended) and upload the contents of this folder, including `.gitignore` and `.streamlit/`.
2. Sign in at https://share.streamlit.io with GitHub.
3. Create an app: choose the repository, branch `main`, main file `app.py`.
4. Limit who can view the app in its sharing settings.
5. Open the app and load your `config.json` in the sidebar.

GitHub Pages will not work: it serves static files only, and this app needs Python.

## Keys and data

- Never commit `config.json`. `.gitignore` excludes it from git, but not from drag-and-drop uploads on github.com.
- The uploaded key is used in server memory for your session and is not written to disk by the app.
- Test prompts are sent to the endpoint in your config. The app server (for example Streamlit's) also handles them.

## Changing the test logic

`app.py` uses `eval_core.py`. If you edit test cases in the notebook, make the same edit there,
or add `kb.jsonl`, `cases.jsonl` or `replay.jsonl` to a `data/` folder, which the app reads.
