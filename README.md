# Silong Solar

A responsive website concept for a Philippine rooftop solar installer. It includes a sample proposal, assessment process, FAQs and an interactive assessment form.

## Preview locally

Run this from the folder containing index.html.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. Use sample details to try the assessment form and confirmation. The form runs in preview mode and sends no data.

## Push through Codex

Create an empty GitHub repository, then open this extracted folder in Codex. Replace OWNER/REPO in this prompt with your repository.

> Initialize this folder as a Git repository, commit the website and push main to https://github.com/OWNER/REPO.git. Check the Git remote first and verify the pushed commit.

Equivalent commands for a new empty repository:

```sh
git init -b main
git add .
git commit -m "Add Silong Solar website"
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin main
```

## Host on GitHub Pages

If Pages is available for your repository, go to Settings → Pages. Choose Deploy from a branch, then select main and / (root). Use the URL GitHub shows after deployment. All site assets use relative paths so the site can work under a repository subpath.

## Customize for a real installer

Replace the working name, illustrative roof photo and sample copy in index.html. Add verified locations, credentials, projects, assessment fees and warranty terms. Connect the form to your chosen lead endpoint or CRM, update the form notice, and test the full submission and follow-up flow before collecting real inquiries. Remove or adjust the form-action content security policy only if your final form integration requires it.
