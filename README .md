NextWork Security & Secrets Manager

This project demonstrates how to secure an application by removing hardcoded AWS credentials and retrieving them dynamically from AWS Secrets Manager instead.

 What I Did
- Migrated AWS credentials out of config.py into AWS Secrets Manager.
- Updated the app to fetch credentials at runtime using boto3.
- Cleaned Git history (git rebase -i --root) to remove the commit that had hardcoded keys before pushing to GitHub.
