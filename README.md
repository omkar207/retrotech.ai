# RetroTechAI (local copy)

This folder appears to be an archive of web assets and local site files for a RetroTech project.

What this repo contains
- Static site files and vendor assets (cdnjs, unpkg, etc.)

How to push to GitHub
1. Create a repository on GitHub (do not initialize with a README or .gitignore if you want to push this local repo).
2. In this folder (PowerShell):
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main

If you see errors about large files, consider using Git LFS or removing very large binary files before pushing.

License and notes
- This README is minimal. Update with project-specific notes, license, and usage instructions as needed.
