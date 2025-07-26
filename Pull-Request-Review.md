# Pull Request Review


### Guidelines

* We will start a new branch from main for each new task. One person looks at a teammate's pull request to verify if the code is correct and it won’t hinder the main branch. The same person who reviewed the code will merge it. Each pull request should be easy to read and understand while allowing others to know what is being changed to main. Pull requests are created after branches are pushed to the server for merging into main. We must adhere to the following checklist to ensure that main is never broken and each pull request runs successfully.

# ✅ GitHub Contribution Checklist

## 🔄 Before Committing
- [ ] Ensure your branch is **up to date** with the latest changes from `main` (or the relevant base branch).
- [ ] Write **clear and concise commit messages** summarizing your changes.
- [ ] Check for **errors and linting issues** using automated tools or manual review.
- [ ] Run **all tests locally** and ensure everything passes.
- [ ] Verify **code style** matches project guidelines.
- [ ] Ensure your changes are **necessary** and do not introduce unnecessary code.
- [ ] Write or update **documentation** if applicable.

---

## 🚀 Opening a Pull Request (PR)
- [ ] Choose the **correct base branch** (e.g., `main` or `develop`).
- [ ] Provide a **clear PR title** summarizing the change.
- [ ] Write a **detailed PR description** explaining:
  - What was changed.
  - Why the change was made.
  - Any **dependencies or related issues**.
  - Link relevant issues (e.g., `Closes #123` if resolving a GitHub issue).
  - Add **screenshots or logs** if applicable (UI changes, bug fixes, etc.).
- [ ] Request **reviewers** (team members, maintainers, or relevant stakeholders).
- [ ] Assign appropriate **labels** (e.g., `bug`, `enhancement`, `documentation`).

---

## 🔎 After Opening the PR
- [ ] Monitor **comments and feedback** from reviewers.
- [ ] Make **requested changes** and push updates.
- [ ] **Rebase** if necessary to resolve conflicts.
- [ ] Confirm **all CI/CD checks pass** before merging.
- [ ] **Squash and merge** (if the team follows a squashing policy).
- [ ] **Delete the branch** after merging (if not needed for future work).
- [ ] **Final check**: Ensure all requirements are met before committing.
- [ ] Run `run.sh` to verify the program is working **before pushing to the server**.
