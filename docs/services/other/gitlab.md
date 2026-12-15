# GitLab

PIC hosts a GitLab instance at **gitlab.pic.es** for code repository hosting and collaboration.

## Overview

GitLab provides:

- **Git repositories** - Version control for code
- **Issue tracking** - Bug reports and feature requests
- **CI/CD pipelines** - Automated testing and deployment
- **Code review** - Merge requests and reviews
- **Wiki** - Project documentation

**Access**: [gitlab.pic.es](https://gitlab.pic.es)

## Getting Started

### Authentication

Log in with your PIC credentials at [gitlab.pic.es](https://gitlab.pic.es).

### SSH Key Setup

For command-line Git operations, set up SSH keys:

1. Generate a key (if you don't have one):
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```

2. Copy your public key:
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

3. Add to GitLab:
   - Go to **User Settings** → **SSH Keys**
   - Paste your public key
   - Click **Add key**

### Clone a Repository

```bash
# Using SSH (recommended)
git clone git@gitlab.pic.es:group/project.git

# Using HTTPS
git clone https://gitlab.pic.es/group/project.git
```

## Basic Git Workflow

### Configure Git

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

### Common Commands

```bash
# Check status
git status

# Add changes
git add filename
git add .

# Commit
git commit -m "Description of changes"

# Push to remote
git push origin main

# Pull latest changes
git pull origin main
```

### Branching

```bash
# Create and switch to new branch
git checkout -b feature-name

# Switch branches
git checkout main

# Push new branch
git push -u origin feature-name

# Merge branch
git checkout main
git merge feature-name
```

## GitLab Features

### Issues

Create issues for:
- Bug reports
- Feature requests
- Tasks and documentation

Access via project → **Issues** → **New issue**

### Merge Requests

For code review:

1. Create a feature branch
2. Make your changes and push
3. Create a Merge Request in GitLab
4. Request review
5. Merge after approval

### CI/CD Pipelines

Automate testing with `.gitlab-ci.yml`:

```yaml
stages:
  - test
  - build

test:
  stage: test
  script:
    - python -m pytest tests/

build:
  stage: build
  script:
    - python setup.py build
```

### Wiki

Project documentation can be maintained in the GitLab wiki:

- Access via project → **Wiki**
- Supports Markdown formatting
- Version controlled

## Using Git on PIC

### From Login Machines

Git is available on login machines:

```bash
ssh username@ui.pic.es
cd /path/to/repo
git pull
git status
```

### From JupyterHub

JupyterHub includes a Git extension:

1. Open JupyterLab
2. Use the Git panel (left sidebar)
3. Clone, commit, push through the GUI

Or use terminal:
```bash
# Open terminal in JupyterLab
git clone git@gitlab.pic.es:group/project.git
```

### In HTCondor Jobs

Clone repositories in job scripts:

```bash
#!/bin/bash
# job_script.sh

# Clone repository
git clone https://gitlab.pic.es/group/project.git
cd project

# Run analysis
python analyze.py
```

!!! tip
    For private repositories in HTCondor jobs, consider using HTTPS with tokens or cloning beforehand.

## Best Practices

### Commit Messages

Write clear commit messages:

```
Add feature X for processing Y

- Implement function A
- Update configuration
- Add tests for new feature
```

### .gitignore

Exclude unnecessary files:

```
# Python
__pycache__/
*.pyc
.ipynb_checkpoints/

# Data files (usually too large)
*.csv
*.h5
data/

# Virtual environments
venv/
.env/

# IDE
.vscode/
.idea/
```

### Repository Structure

Recommended project structure:

```
project/
├── README.md
├── .gitignore
├── .gitlab-ci.yml
├── requirements.txt
├── setup.py
├── src/
│   └── package/
├── tests/
├── docs/
└── notebooks/
```

## Troubleshooting

### Authentication Issues

**SSH key not working:**
```bash
# Test SSH connection
ssh -T git@gitlab.pic.es

# Check key is loaded
ssh-add -l

# Add key if needed
ssh-add ~/.ssh/id_ed25519
```

**HTTPS password prompts:**
Consider using SSH instead, or configure credential caching:
```bash
git config --global credential.helper cache
```

### Permission Denied

- Check you have access to the repository
- Verify SSH key is added to GitLab
- For group projects, confirm membership

### Large Files

Git is not ideal for large data files. Use:
- Git LFS for tracked large files
- Separate storage for datasets
- `.gitignore` to exclude data

## Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitLab Documentation](https://docs.gitlab.com/)

## Related Documentation

- [JupyterHub](../user-interfaces/jupyterhub.md) - Git extension
- [HTCondor](../distributed-computing/htcondor.md) - Using Git in jobs
