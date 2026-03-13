# Connecting to equity-research-app

This guide explains how to connect to the `BarunHunt1023/equity-research-app` repository.

## Clone the Repository

```bash
# Via HTTPS
git clone https://github.com/BarunHunt1023/equity-research-app.git

# Via SSH (requires SSH key configured on GitHub)
git clone git@github.com:BarunHunt1023/equity-research-app.git
```

## Add as a Remote (if you already have a local repo)

```bash
git remote add origin https://github.com/BarunHunt1023/equity-research-app.git

# Verify the remote was added
git remote -v
```

## Fetch and Pull Changes

```bash
# Fetch all branches from the remote
git fetch origin

# Pull the latest changes on the main branch
git pull origin main
```

## Push Changes

```bash
# Push your local branch to the remote
git push -u origin <your-branch-name>

# Example: push to main
git push -u origin main
```

## Repository Structure

```
equity-research-app/
├── backend/        # Python backend (FastAPI/Flask)
├── frontend/       # Frontend application
├── .gitignore
├── .python-version
├── build.sh        # Build script
├── render.yaml     # Render deployment config
└── setup_local.sh  # Local setup script
```

## Local Setup

```bash
# After cloning, run the local setup script
cd equity-research-app
bash setup_local.sh
```

## Deployment

The app is configured for deployment on **Render** via `render.yaml`.

See `build.sh` for the build process.
