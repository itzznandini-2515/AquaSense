# AquaSense – Learning Notes

## 1. Git and GitHub

**Git:** A version control system used to track changes in files and code.

**GitHub:** An online platform used to host Git repositories and collaborate on software projects.

## 2. What is a `.gitignore` file?

A `.gitignore` file tells Git which files and folders should not be tracked in a repository.

### Why do we use it?
- Prevent unnecessary files from being uploaded.
- Keep the repository organised.
- Exclude temporary and cache files.
- Help protect sensitive configuration files.

### Examples

- `__pycache__/` – Python cache folders.
- `*.pyc` – Compiled Python files.
- `.venv/` – Virtual environment.
- `.env` – Environment configuration file.
- `.ipynb_checkpoints/` – Jupyter checkpoint files.

### Important
`.gitignore` does not automatically remove files that Git is already tracking.

## 3. Key takeaway

Git tracks project changes, GitHub hosts the repository, and `.gitignore` helps keep unnecessary files out of version control.
