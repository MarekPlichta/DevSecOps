#############
  GitIgnore
#############

create, commit and push .gitignore to the repo
the file must contain every format that you want git to ignore during commits
only formats are available to be ignored, not full files

correct:
--------
.env
.py
.tfstate
.pem

incorrect:
----------
password.env
cert.pem
*.pem
*.env




###################
  pre-commit hook
###################
manually create a pre-commit hook to scan for potential secrets or sensitive files stored in file configurations - config.yaml, python.py etc...

cd .git
cd hooks
vi pre-commit.sh

paste the custom pre commit hook

#!/bin/bash

echo "🔍 Running native pre-commit hook..."

if git diff --cached | grep -i "secret"; then
  echo "❌ Secret detected. Commit blocked."
  exit 1
fi

echo "✅ Commit passed security checks."
exit 0


during each commit the system will run git diff and search for the keyword "secret"
if it finds it, the commit is blocked, otherwise it runs


make the script executable
chmod +x pre-commit



Test it:

echo "my-secret=123" > myFiles/Git/precommittest.txt 

git add myFiles/Git/precommittest.txt

adding it should work without a problem

committing should be blocked

git commit -m "manual pre commit test"

🔍 Running native pre-commit hook...
+my-secret=12345
❌ Secret detected. Commit blocked.





To avoid having to write complex script containing each possible secret variations, use a pre-commit framework pre-commit.com which uses GitLeaks to scan for secrets

1. Install pip
sudo yum install python3-pip

install pre-commit
pip install pre-commit

check the version
pre-commit --version


Add a new file called .pre-commit-config.yaml at the root of the repo with the following content
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.2
    hooks:
      - id: gitleaks


update it to the latest version and install it
pre-commit autoupdate
pre-commit install


now try to add a secret to a file and push it to the repo
echo "AWS_SECRET_ACCESS_KEY=AKIA12345789" > secrets.env

git add secrets.env
git commit -m "adding secrets"


