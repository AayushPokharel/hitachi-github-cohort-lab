# Task 2 – Local Security Controls

## Outcome

By the end of this task:

- Every commit is checked locally by pre-commit.
- Secrets are blocked before they enter Git history.
- Your hook config and secret baseline are committed to `main` (still open at this point).

---

## Step 1 – Create a Python Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

## Step 2 – Install the Tools

```bash
pip install pre-commit detect-secrets yamllint
```

Verify:

```bash
pre-commit --version
detect-secrets --version
yamllint --version
```

---

## Step 3 – Create the pre-commit Config

```bash
cat > .pre-commit-config.yaml <<'YAML'
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: check-merge-conflict
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: check-yaml
        args: [--allow-multiple-documents]

  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.5.0
    hooks:
      - id: detect-secrets
        args: [--baseline, .secrets.baseline]

  - repo: https://github.com/adrienverge/yamllint
    rev: v1.35.1
    hooks:
      - id: yamllint
        args: [-d, relaxed]
YAML
```

> If any `rev` is out of date, run `pre-commit autoupdate` to bump them.

---

## Step 4 – Generate the Secret Baseline

```bash
detect-secrets scan > .secrets.baseline
```

---

## Step 5 – Install and Run the Hooks

```bash
pre-commit install
pre-commit run --all-files
```

Expected (roughly):

```
check-yaml...............Passed
detect-secrets...........Passed
yamllint.................Passed
```

---

## Step 6 – Prove Secret Detection Works

```bash
cat > secrets.txt <<'TXT'
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
TXT

git add secrets.txt
git commit -m "Testing secret detection"
```

The commit must **fail**:

```
Detect secrets...........Failed
```

Clean up:

```bash
rm secrets.txt
git restore --staged secrets.txt 2>/dev/null || true
```

---

## Step 7 – Commit the Controls to `main`

```bash
git add .pre-commit-config.yaml .secrets.baseline
git commit -m "Add local security controls"
git push origin main
```

---

## Checkpoint

- pre-commit is installed and passes on all files.
- A fake secret was blocked before commit.
- `.pre-commit-config.yaml` and `.secrets.baseline` are in `main`.
