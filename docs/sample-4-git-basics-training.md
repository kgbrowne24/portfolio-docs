---
title: "Sample 4: Git Basics for Documentation Writers"
sidebar_position: 4
description: A 45-60 minute training module with objectives, agenda, hands-on exercise, job aid, and knowledge check.
---


## About This Sample

**Objective:** Demonstrate how to develop task-oriented technical training that helps beginners learn foundational Git concepts and workflows.

**Audience:** Technical writers new to docs-as-code workflows. <br />

**Tools:** Git, GitHub, Terminal, Visual Studio Code. <br/>

**Length:** 45-60 minutes, instructor-led or self-guided. <br />

**Prerequisites:** Git installed, a GitHub account, a text editor, and access to a terminal (Terminal on macOS, or Git Bash or PowerShell on Windows).<br />

**Approach:** Designed an introductory training module that combines plain-language explanations, practical command examples, and hands-on exercises. Organized the content progressively, introducing core concepts before asking learners to apply them.

**Key documentation decisions:**
- Used accessible language to explain unfamiliar technical concepts without oversimplifying them.
- Sequenced the material from foundational concepts to practical Git workflows.
- Included command-line examples to reinforce learning through application.
- Structured the training around tasks learners are likely to perform in a real development environment.
- Incorporated hands-on practice to help learners build confidence using Git.

**Skills demonstrated:** Technical training, instructional design, developer education, task-based documentation, and technical communication.

## Learning objectives

By the end of this module, learners will be able to:

- Explain what version control is and why docs teams use it
- Clone a repository and create a branch
- Edit a Markdown file, then commit and push the change
- Open a pull request for review

## Agenda

| Time      | Activity                                         |
| --------- | ------------------------------------------------ |
| 0–5 min   | Introduction: Why docs teams use Git             |
| 5–20 min  | Demo: fork, clone, branch, edit, commit          |
| 20–40 min | Hands-on exercise: fix a typo in a practice repo |
| 40–55 min | Pull requests and review                         |
| 55–60 min | Knowledge check and questions                    |


## 1. Introduction: Why docs teams use Git

Git is a version control system that tracks changes to files over time. It enables documentation writers to collaborate, maintain a history of revisions, and manage updates without overwriting each other's work.

In a docs-as-code workflow, documentation is managed using many of the same tools and processes developers use to manage software.

### Git vs. GitHub

Git tracks and manages changes to files on your computer. GitHub hosts Git repositories online and provides tools for collaboration, review, and sharing.

### Key concepts

| Term | Description |
| --- | --- |
| Repository (repo) | A collection of project files and their revision history. |
| Fork | A personal copy of a repository hosted on GitHub. |
| Clone | A local copy of a repository. |
| Branch | An independent line of development where you can make changes without affecting the main branch. |
| Commit | A recorded set of changes with a descriptive message. |
| Push | Sends local commits to a remote repository. |
| Pull request (PR) | A request to review and merge changes. |

### Why it matters

Git enables documentation teams to:

- Track what changed, when, and by whom.
- Work on updates independently.
- Review changes before publication.
- Recover previous versions of documentation.
- Coordinate documentation updates with software releases.


## 2. Demo: Fork, clone, branch, edit, commit

In this demonstration, you'll follow a basic Git workflow to understand how documentation changes are recorded locally.

### Set up Git (first time only)

Tell Git who you are, so your commits carry your name. Use the email address on your GitHub account:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Step 1: Fork the repository

1. Open the [Git practice repository](https://github.com/kgbrowne24/git-practice).
2. Select **Fork** in the upper-right corner.
3. Select **Create fork**.

You now have a copy of the repository in your own GitHub account.

### Step 2: Clone your fork

Open Terminal and run the following command, replacing `YOUR-USERNAME` with your GitHub username:

```bash
git clone https://github.com/YOUR-USERNAME/git-practice.git
```

Navigate to the repository:

```bash
cd git-practice
```

### Step 3: Create a branch

Create and switch to a new branch:

```bash
git switch -c demo-edit
```

This allows you to make changes without modifying the `main` branch.

### Step 4: Create a Markdown file

Using your text editor, create a file named `demo.md` in the `git-practice` folder.

Add the following content and save the file:

```markdown
# Git Demonstration

This is my first documentation change using Git.
```

Check the status of your repository:

```bash
git status
```

Git identifies the new file as untracked.

### Step 5: Stage and commit the change

Stage the file:

```bash
git add demo.md
```

Commit the change with a descriptive message:

```bash
git commit -m "Add Git demonstration file"
```

### Step 6: Verify the commit

View your most recent commit:

```bash
git log -1
```

Return to the main branch before starting the next exercise:

```bash
git switch main
```

Your demonstration change is saved on the `demo-edit` branch. It has not been uploaded to GitHub or merged into `main`.




## 3. Hands-on exercise: Fix a typo

Now that you've seen the basic workflow, apply what you've learned to a real documentation task.

### Scenario

You've identified a typo in a project's README file. Your task is to correct it and prepare the change for review.

### Step 1: Prepare your workspace

If you completed the demonstration, continue working in your local `git-practice` repository.

Otherwise, set up Git, then fork and clone the [Git practice repository](https://github.com/kgbrowne24/git-practice) using the instructions in the previous section.

Make sure you're on the main branch:

```bash
git switch main
```

### Step 2: Create a working branch

Create a branch using your name. Replace `your-name` with your own name, using lowercase letters and hyphens and no spaces (for example, `kelly-browne`):

```bash
git switch -c your-name-typo-fix
```

### Step 3: Correct the typo

1. Open `README.md` in your text editor.
2. Find the typo in the **Your task** section. There is one misspelled word.
3. Correct the word and save the file.

Review your changes:

```bash
git diff
```

**Expected result:** Git shows one line removed (marked with a minus sign) and one line added (marked with a plus sign). The only difference between them is the corrected word.

### Step 4: Stage and commit your change

```bash
git add README.md
git commit -m "Fix typo in README"
```

### Step 5: Push your branch

Send your committed change to your GitHub repository:

```bash
git push -u origin your-name-typo-fix
```

If prompted, authenticate with GitHub.

:::note[Signing in to GitHub]
The first time you push, Git asks for your GitHub username and a password. GitHub doesn't accept your account password here, so use a personal access token:

1. On GitHub, go to **Settings > Developer settings > Personal access tokens > Tokens (classic)**.
2. Select **Generate new token (classic)**, name it, and check the **repo** box.
3. Copy the token right away, since GitHub only shows it once, and paste it when Git asks for your password.
:::

### Verify your work

Open your fork on GitHub and confirm that:

- Your new branch is available.
- The typo is corrected on your branch.
- Your commit message appears in the commit history.
- The main branch remains unchanged.

Your change is now ready for review.


## 4. Pull requests and review

A pull request (PR) proposes changes to a repository and provides a space for teammates to review, discuss, and approve those changes before merging them.

For documentation teams, pull requests provide an opportunity to verify technical accuracy, editorial quality, and adherence to documentation standards.

### Step 1: Open a pull request

1. Navigate to your fork on GitHub.
2. Select **Compare & pull request** for your working branch. If the banner is unavailable, use the **Pull requests** tab to create a new pull request.
3. Verify the source and destination branches:

   | Setting | Value |
   | --- | --- |
   | Base repository | `kgbrowne24/git-practice` |
   | Base branch | `main` |
   | Head repository | Your fork |
   | Compare branch | `your-name-typo-fix` |

4. Enter a descriptive title, such as `Fix typo in README`.
5. Add a brief description explaining your change.
6. Select **Create pull request**.

### Step 2: Review your changes

Open the **Files changed** tab in your pull request.

GitHub highlights removed content in red and added content in green.

Before requesting a review, confirm that:

- The intended change is present.
- No unrelated changes are included.
- The title and description accurately describe the update.

### Step 3: Understand the review process

A reviewer can:

- **Comment:** Provide feedback or ask questions.
- **Approve:** Indicate that the changes are ready to merge.
- **Request changes:** Identify issues that need to be addressed.

If revisions are requested, make additional changes on the same branch, commit them, and push again. The pull request updates automatically.

### Exercise complete

You've now completed a standard documentation contribution workflow, from creating a branch to submitting changes for review.

Practice pull requests in this repository are closed without merging so the exercise remains available to future learners.


## Job aid: Git quick reference

| I want to… | Command |
| --- | --- |
| Copy a repository to my computer | `git clone <url>` |
| Create and switch to a new branch | `git switch -c <branch-name>` |
| See which files I've changed | `git status` |
| Stage a file for commit | `git add <file>` |
| Save my staged changes | `git commit -m "Describe the change"` |
| Send my branch to GitHub | `git push -u origin <branch-name>` |
| Get the latest changes | `git pull` |
| View unstaged changes to tracked files  | `git diff` |
| Switch to the main branch | `git switch main`  |
| View the most recent commit |  `git log -1` |

:::tip
**Good commit messages** are short and say what changed and why. For example: *Fix broken link in setup guide*.
:::

## Knowledge check

1. What does a branch let you do?
2. Which command shows which files you've changed?
3. What is a pull request for?
4. Why is a clear commit message useful?
5. After you run `git commit`, is your change on GitHub yet?
6. What's the difference between Git and GitHub?


<details>
  <summary>**Answers**</summary>
  1. Work on changes without affecting the main version of the files.
  2. `git status`
  3. Asking teammates to review your changes before they're merged.
  4. It helps reviewers and future you understand what changed and why.
  5. No. You need to run `git push` to send it to GitHub.
  6. Git tracks changes on your computer; GitHub hosts repositories online and adds collaboration tools.
</details>



