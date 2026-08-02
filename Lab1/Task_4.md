# Task 4 – Configure Local Security Controls

## Outcome

By the end of this task:

- Every commit will be checked locally.
- Secrets will be detected before they enter Git history.
- YAML syntax will be validated.
- Terraform formatting and validation will run automatically.

---

## Step 0 - Create the Python Virtual Environment


Create and Activate the virtual environment.
```
python3 -m venv .venv
source .venv/bin/activate
```

## Step 1 – Install Required Packages

Install the required Python packages.

```bash
pip install \
pre-commit \
detect-secrets \
yamllint
```

Verify.

```bash
pre-commit --version

detect-secrets --version

yamllint --version
```

---

## Step 2 – Create the pre-commit Configuration

Create the configuration file.

```bash
touch .pre-commit-config.yaml
```

Open the file.

```bash
nano .pre-commit-config.yaml
```

Paste the following configuration.

```yaml
repos:

- repo: https://github.com/pre-commit/pre-commit-hooks
  rev: v4.6.0
  hooks:
    - id: check-merge-conflict
    - id: end-of-file-fixer
    - id: trailing-whitespace
    - id: check-yaml
      args:
        - --allow-multiple-documents

- repo: https://github.com/Yelp/detect-secrets
  rev: v1.5.0
  hooks:
    - id: detect-secrets
      args:
        - --baseline
        - .secrets.baseline

- repo: https://github.com/antonbabenko/pre-commit-terraform
  rev: v1.99.0
  hooks:
    - id: terraform_fmt
    - id: terraform_validate
```

Save the file.

---

## Step 3 – Generate the Secret Baseline

Generate the baseline.

```bash
detect-secrets scan > .secrets.baseline
```

---

## Step 4 – Install the Git Hooks

```bash
pre-commit install
```

Expected output.

```
pre-commit installed at .git/hooks/pre-commit
```

---

## Step 5 – Validate the Repository

Run every hook.

```bash
pre-commit run --all-files
```

Expected output.

```
check-yaml........................Passed

detect-secrets....................Passed

terraform_fmt.....................Passed
```

---

## Step 6 – Verify Secret Detection

Create a temporary file.

```bash
nano secrets.txt
```

Paste the following fake AWS credentials.

```text
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE

AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

Attempt to commit.

```bash
git add secrets.txt

git commit -m "Testing secret detection"
```

The commit should fail.

Example output.

```
Detect Secrets................................Failed
```

Delete the file.

```bash
rm secrets.txt
```

Reset Git.

```bash
git restore --staged .
```

---

## Checkpoint

Confirm the following.

- pre-commit is installed.
- detect-secrets is working.
- YAML validation passes.
- Secret detection prevented the commit.

Your instructor should verify that the secret commit was blocked before continuing.
