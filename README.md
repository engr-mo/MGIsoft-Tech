# MGIsoft Tech — Website

This repository contains the static website for MGIsoft Tech (HTML/CSS/JS).

Quick deploy options:

- Deploy via Netlify (recommended):
  - Option A (Drag & Drop): open https://app.netlify.com/drop and drop the project folder (select the files inside the folder).
  - Option B (Git integration): push this repo to GitHub/GitLab/Bitbucket and connect the repository in the Netlify dashboard.
  - Option C (Netlify CLI): install the CLI and run the commands below.

Netlify CLI deploy (one-time setup):

```bash
# install netlify CLI (if needed)
npm install -g netlify-cli

# login (opens browser to authenticate)
netlify login

# from repo root: create a draft deploy
netlify deploy --dir=. 

# to create a production deploy interactively
netlify deploy --dir=. --prod
```

Notes:
- The site is a static site — no build step is required. Netlify's `publish` directory is set to the repository root in `netlify.toml`.
- I initialized a local Git repository and added the first commit. To connect with Netlify's Git integration, push the repo to your remote provider (GitHub/GitLab/Bitbucket) and follow Netlify's "New site from Git" flow.

If you want, I can try to push to a remote for you — provide a GitHub repository URL or instruct me to create one (note: creating GitHub repos requires a token you must provide manually).
