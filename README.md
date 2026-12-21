# Dev Journal

A developer knowledge journal containing AI-assisted programming notes, examples, and learning resources.

## Topics

- Data structures and algorithms (C++)
- Python, AI engineering and machine learning
- Full-stack development and cloud engineering
- Git, open-source practices and testing

## Entry format

Each dated entry in `entries/` covers one distinct concept, with a concise explanation, a practical example or exercise, pitfalls and a useful next step.

## Contribution Guardian

This repository may receive one automated educational entry on a day without a verified GitHub contribution. Automated entries are explicitly labeled **AI-generated — review pending**. They are study resources, not evidence that the repository owner personally completed an exercise or mastered a topic.

No empty commits, fabricated activity claims, backdating, or edits to unrelated repositories.

## Independent GitHub Actions backup

The [Contribution Guardian Backup workflow](.github/workflows/contribution-guardian.yml) runs at 10:00 PM IST using GitHub-hosted runners and its short-lived, repository-scoped token. It checks the live **visible** contribution calendar and today's journal activity, never overwrites an entry, and stops on an unavailable or ambiguous API response. Private contributions not visible to the workflow may be missed.

The backup creates deterministic, date-seeded DSA practice exercises with reference-checked answers (six rotating concepts). These are automated practice resources, not evidence of personal completion. No ChatGPT session, external AI API key, or running laptop is required. To check the workflow without writing an entry, open Actions → Contribution Guardian Backup → Run workflow and leave `dry_run` enabled. To stop the backup, disable the workflow in Actions. GitHub may delay or disable scheduled workflows, including after prolonged public-repository inactivity.
