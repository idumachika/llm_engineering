# Open a PR that meets community requirements

Your current branch `email-subject-line-suggester` includes changes **outside** `community-contributions` (week8, .vscode, pyproject.toml, uv.lock). The course asks that the PR **only** change files under `community-contributions`.

Do this in your terminal from the repo root:

## 1. Create a clean branch from upstream main

```bash
cd /Users/mac/Documents/llm_engineering/llm_engineering
git fetch origin main
git checkout -b community-contributions-pr origin/main
```

## 2. Bring only your community-contributions files from your branch

```bash
git checkout email-subject-line-suggester -- \
  week1/community-contributions/FIX_GITHUB_PUSH.md \
  week1/community-contributions/HOW_TO_SUBMIT_PR.md \
  week1/community-contributions/email_subject_line_suggester_openrouter.ipynb \
  week1/community-contributions/idumachika/
```

(If a path fails because it doesn’t exist on `email-subject-line-suggester`, skip that line and run again.)

## 3. Commit and push

```bash
git add week1/community-contributions/
git status
git commit -m "Community contributions: docs, email subject suggester, technical tutor"
git push myfork community-contributions-pr
```

## 4. Open the PR on GitHub

- Go to: **https://github.com/idumachika/llm_engineering**
- You should see **“Compare & pull request”** for `community-contributions-pr`.
- Base repo: **ed-donner/llm_engineering**, base branch: **main**.
- Title/description: e.g. “Add community contributions (docs, email subject suggester, technical tutor)”.
- Submit the PR.

## Checklist (from course)

- [x] PR only contains changes under **community-contributions**
- [ ] Notebook outputs are **cleared** or minimal (check the .ipynb files if needed)
- [ ] Under **2,000 lines** total (this PR should be well under that)
