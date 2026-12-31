# Publish your challenge on GitHub

## Option 1 — GitHub website

1. Open https://github.com/new and sign in.
2. Repository name: **cpp-in-15-days**.
3. Description: **405 C++ practice questions in 15 days, from fundamentals to DSA basics.**
4. Choose Public or Private. To start without conflicting starter files, do not add another README, .gitignore or license.
5. Create the repository, then select **uploading an existing file** if shown (or **Add file → Upload files**).
6. Extract the ZIP and open the extracted `cpp-in-15-days` folder. Drag its contents, including all day folders, into the upload page. Do not upload just the ZIP file.
7. Commit with message `Initial commit: C++ in 15 days challenge`.

If the website upload does not preserve nested folders or hidden files, use Git below.

## Option 2 — Git from Windows PowerShell (recommended)

Open the extracted project folder in VS Code and open a PowerShell terminal. Create an empty repository on GitHub first, then run:

```powershell
git init -b main
git add .
git commit -m "Initial commit: C++ in 15 days challenge"
git remote add origin https://github.com/YOUR_USERNAME/cpp-in-15-days.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username. Git may prompt for sign-in. If your Git version does not support `git init -b main`, run `git init` then `git branch -M main` instead.

## Daily progress

After adding your own solution files and ticking checkboxes, run:

```powershell
git add .
git commit -m "Complete Day 01 practice"
git push
```

Change the commit message to reflect your actual daily progress. A GitHub profile contribution depends on GitHub's contribution eligibility rules and account configuration.

The included MIT license is a suggested starting choice. Review it before publishing; remove or replace it if you prefer different licensing terms.
