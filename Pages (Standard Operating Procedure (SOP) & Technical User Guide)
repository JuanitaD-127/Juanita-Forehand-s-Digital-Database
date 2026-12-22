# Version Control & Collaborative Documentation Workflows Using GitHub

**A user guide for non-coders: branches, pull requests, and revision tracking**  
**Author:** Juanita D. Forehand · **Version:** 1.0 · **Last updated:** December 21, 2026

---

## 1. Who This Guide Is For

GitHub is best known as a home for software, but it is also one of the best tools ever built for writing and reviewing documents together. Policies, handbooks, project plans, grant proposals, runbooks, and training materials all benefit from the same safety net that engineers rely on: every change is recorded, reviewed, and reversible.

This guide is for writers, analysts, project managers, HR and operations staff, students, and anyone else who works with documents but has never written code. You do not need to install anything or use a command line. Everything here can be done in a web browser.

**By the end of this guide, you will be able to:**
* Explain version control in plain language.
* Create a branch so you can edit safely without touching the live document.
* Save your work with clear commits.
* Submit a pull request and respond to reviewer feedback.
* Merge approved changes and track the full revision history of any file.
* Recover from common mistakes.

---

## 2. The Big Idea in Plain English

If you have used **Track Changes** in Word or **Version History** in Google Docs, you already understand the goal. GitHub adds structure: a way to propose changes, have them reviewed, and approve them before they become official.

Imagine the official document is a master copy locked in a cabinet. To edit it, you make a photocopy, write your changes on the copy, and hand it to a colleague. They review your marked-up pages, ask for tweaks, and once everyone agrees, your changes are folded into the master. Nobody ever loses the earlier versions.

| GitHub Term | Plain English Meaning | Everyday Comparison |
| :--- | :--- | :--- |
| **Repository (repo)** | A project folder that stores your files and their complete history | A shared drive folder with a built-in time machine |
| **Main branch** | The official, approved version | The master copy in the cabinet |
| **Branch** | A separate working copy where you can make changes safely | A photocopy you can scribble on |
| **Commit** | A saved snapshot of your changes, with a short note explaining why | Save As, plus a sticky note |
| **Pull request (PR)** | A formal request to merge your branch into `main`, open for review | Handing your marked-up copy to a reviewer |
| **Review** | Comments, suggestions, and approval from teammates | Margin comments in a document |
| **Merge** | Combining approved changes into the `main` branch | Updating the master copy |
| **Issue** | A tracked task, question, or bug report | A ticket or to-do item |
| **Fork** | Your own personal copy of someone else’s repo | Photocopying the whole binder |

---

## 3. Before You Start

* **A GitHub account:** Sign up for free at [github.com](https://github.com).
* **Access to a repository:** Either create your own (click the **`+`** icon at the top right, then **New repository**) or ask a teammate to add you as a collaborator.
* **Basic Markdown:** Documents on GitHub are commonly written in Markdown (files ending in `.md`), a simple way to format text. A heading is `# Title`, bold is `**bold**`, and a bullet list starts each line with `-`. You can learn the basics in about ten minutes.
* **A practice repo:** If you are new, create a repository called `docs-practice` with a README file and experiment there before touching real work.

> *Note: GitHub updates its interface from time to time, so button labels and positions may differ slightly from what is described below.*

---

## 4. The Workflow at a Glance

1. **Branch:** Create a new branch from `main`.
2. **Edit:** Change the document on your branch.
3. **Commit:** Save your changes with a clear message.
4. **Pull request:** Ask for your changes to be reviewed.
5. **Review:** Discuss, revise, and get approval.
6. **Merge:** Fold your approved changes into `main`.
7. **Track:** Use the history to see who changed what, when, and why.

---

## 5. Step-by-Step Guide

### Step 1: Create a Branch
*Branches keep your work-in-progress away from the approved version.*

1. Open the repository’s main page.
2. Click the **branch dropdown** at the top left (it shows `main`).
3. Type a new branch name in the search box.
4. Click **Create branch: your-name from main**.

> **Naming tip:** Use short, descriptive names with dashes and no spaces, such as `update-vacation-policy` or `fix-typos-onboarding-guide`. Many teams add a prefix like `docs/` to make the purpose obvious.

### Step 2: Edit the Document
1. Make sure your new branch is selected in the dropdown.
2. Click the file you want to change.
3. Click the **pencil icon** (*Edit this file*) at the top right of the file view.
4. Make your changes. Use the **Preview** tab to check formatting.

### Step 3: Commit Your Changes
*A commit is a saved snapshot. The message you write becomes a permanent part of the document’s history, so make it useful.*

1. Click **Commit changes…**
2. Write a short summary in the first box (aim for under 70 characters).
3. Optionally add more detail in the description box.
4. Confirm the option to **commit to your branch**, not directly to `main`.
5. Click **Commit changes**.

| Weak Message | Strong Message |
| :--- | :--- |
| `edits` | `Clarify remote work eligibility in section 2` |
| `update` | `Fix 2026 holiday dates in leave policy` |
| `final final v2` | `Add escalation contacts to incident runbook` |

*You can make several commits on the same branch. Small, focused commits are easier to review and easier to undo.*

### Step 4: Open a Pull Request
*A pull request is the heart of collaboration on GitHub. It says, "here is what I changed and why; please review it."*

1. After committing, look for the yellow banner that says **Compare & pull request** and click it. *(You can also open the **Pull requests** tab and click **New pull request**.)*
2. Give the pull request a clear title.
3. In the description, explain what changed, why, and anything reviewers should pay attention to.
4. In the right sidebar, choose **Reviewers**, and add **Labels** if your team uses them.
5. Click **Create pull request**. If your work is not ready yet, use the dropdown to choose **Create draft pull request** instead.

**A simple description template you can reuse:**
```markdown
## Summary
What changed and why, in two or three sentences.

## What to check
- Section 3 wording
- Updated contact list

## Related issue
Closes #12
```

### Step 5: Review and Respond to Feedback

**If you are the author:**
* Reviewers leave comments on specific lines. Reply in the thread to discuss.
* To make requested changes, go back to your branch, edit the file, and commit again. The pull request updates automatically.
* Click **Resolve conversation** once a comment has been addressed.

**If you are the reviewer:**
* Open the **Files changed** tab. Additions are green and deletions are red.
* Hover over a line and click the blue **`+`** to leave a comment.
* Use the **suggestion button** in the comment toolbar to propose exact replacement text. The author can accept it with one click.
* Click **Review changes** and choose **Comment**, **Approve**, or **Request changes**.

### Step 6: Merge
*Once the pull request has the approvals your team requires:*

1. Scroll to the bottom of the pull request.
2. Click **Merge pull request**. *(If you see a dropdown, **Squash and merge** is a good default for documents because it combines all your small commits into one tidy entry in the main history.)*
3. Click **Confirm merge**.
4. Click **Delete branch** to keep the repository tidy. The history is preserved, so nothing is lost.

### Step 7: Track Revisions
*This is where the payoff shows up. Every change to every file is recorded.*

* **File history:** Open any file and click **History** at the top right to see every commit that touched it. Click a commit to see exactly what changed.
* **Blame view:** Click **Blame** in the file toolbar to see who last changed each line, and when.
* **Compare versions:** Use the **Compare** view to see the differences between two branches or dates.
* **Snapshots of milestones:** On the repository’s right sidebar, click **Releases** and then **Create a new release** to label an official version such as `v1.0`, which is ideal for policies and published documents.
* **Undo a merged change:** Open the merged pull request and click **Revert**. GitHub creates a new pull request that cleanly reverses it, leaving a transparent audit trail.

---

## 6. Healthy Team Habits

* **Keep pull requests small:** One topic per pull request gets faster, better reviews.
* **Write for your future self:** Clear commit messages and pull request descriptions are documentation too.
* **Never edit `main` directly:** Protect it by using branch protection rules (**Settings** > **Branches**) that require a review before merging.
* **Use Issues to track work:** Link them in your pull request with `Closes #12` and the issue closes automatically when you merge.
* **Assign ownership:** A `CODEOWNERS` file can automatically request review from the right person for each document.
* **Add a `CONTRIBUTING.md`:** A short file explaining how your team prefers to work saves everyone time.
* **Be kind in reviews:** Comment on the document, not the person, and explain your reasoning.

---

## 7. Troubleshooting

| Problem | What to Do |
| :--- | :--- |
| **I edited `main` by mistake** | If you have not committed, click **Cancel changes**. If you committed, ask an admin, or open a PR that reverts the commit. |
| **I can’t edit the file** | You may not have write access. Click **Fork** (top right) to make your own copy, edit there, and open a pull request back to the original. |
