# Contributing to Awesome Agent Infrastructure

Thank you for contributing to **Awesome Agent Infrastructure**!

## Quality Gate for Listed Projects
Every project in the main index must meet all of the following criteria:
1. **Active:** Pushed within the freshness window (not archived, not a fork).
2. **Community-Validated:** `>= 800` GitHub stars and a clear description.
3. **Self-Hostable / Production-Relevant:** Fits one of the 9 core infrastructure sections.

## How to Suggest a Project
1. Open an issue or Pull Request with the repository URL, target section, and a one-line summary of why it belongs.
2. Run local validation before opening a PR:
   ```bash
   python3 -c "import json; json.load(open('manifest.json')); json.load(open('status.json')); print('JSON OK')"
   ```
3. Ensure `README.md` links and formatting pass the `verify.yml` GitHub Actions workflow.
