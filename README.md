# 🛠️ Hacktivist: Git, GitHub & Version Control
**Gator Chapter of the National Society of Black Engineers**

---

Welcome to the **Hacktivist: Git, GitHub & Version Control** workshop! If you're reading this, you're already on GitHub — which means you've taken the first step. This guide will walk you through everything you need to know, from core concepts to your first real contribution.

## 📋 Workshop Overview

| Detail | Info |
|---|---|
| **Topic** | Git, GitHub & Version Control |
| **Format** | Concept instruction + Hands-on lab |
| **Skill Level** | Beginner-friendly |
| **Prerequisites** | A laptop, internet access, a GitHub account |

---

## 🎯 What You'll Learn

By the end of this workshop, you will be able to:

- Explain what version control is and why it matters
- Distinguish between Git (local) and GitHub (remote)
- Use core Git commands in the terminal
- Fork, clone, commit, push, and open a pull request on GitHub

---

## 🗂️ Workshop Outline

1. [Section 1 — Version Control](#section-1--version-control)
2. [Section 2 — Git](#section-2--git)
3. [Section 3 — GitHub](#section-3--github)
4. [Section 4 — Hands-On Lab](#section-4--hands-on-lab)

---

## Section 1 — Version Control

### 📖 Concept

**Version control** is a system that records changes to files over time so you can recall specific versions later. Think of it like *"track changes"* in Google Docs, but for your entire codebase.

### 💡 Why It Matters

Without version control, developers face problems like:
- Overwriting each other's work
- No history of what changed, when, or why
- No easy way to undo a breaking change
- Difficulty collaborating across a team

Version control solves all of this by keeping a full history of every change made to a project.

### 🌍 Real-World Analogy

Imagine writing a group essay where everyone works on the same Google Doc simultaneously. You can see who wrote what, revert to older versions, and merge edits. Version control does this for code — but with far more precision and power.

### Key Terms

- **Repository (repo)** — A project folder tracked by version control
- **Commit** — A saved snapshot of changes
- **Branch** — A parallel version of the project for isolated work
- **Merge** — Combining changes from one branch into another

---

## Section 2 — Git

### 📖 Concept

**Git** is the most widely used version control system in the world. It is:

- **Free & open-source**
- **Distributed** — every developer has a full copy of the project history on their machine
- **Fast** — designed to handle projects of any size

Git lives entirely on your **local machine** and operates through the **command line** (terminal).

### 🔑 Core Git Concepts

| Concept | Description |
|---|---|
| **Working Directory** | Where you edit your files |
| **Staging Area** | A holding zone where you choose what to include in your next commit |
| **Local Repository** | The `.git` folder storing your full project history |
| **Commit** | A saved snapshot with a message describing what changed |

### 🔄 The Git Workflow

```
Edit Files  →  git add  →  git commit  →  (git push to remote)
```

1. You **edit** files in your working directory
2. You **stage** the changes you want to save with `git add`
3. You **commit** those changes with a message using `git commit`
4. (Optionally) you **push** those commits to a remote like GitHub

### ⚙️ Installing Git

**Mac:**
```bash
brew install git
```

**Windows:** Download from [https://git-scm.com/downloads](https://git-scm.com/downloads)

**Linux (Debian/Ubuntu):**
```bash
sudo apt install git
```

**Verify installation:**
```bash
git --version
```

### 🔧 First-Time Git Setup

Before using Git, configure your identity. Run these in your terminal:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

This is how Git labels your commits.

---

## Section 3 — GitHub

### 📖 Concept

**GitHub** is a cloud-based platform that hosts Git repositories online. It adds a collaborative layer on top of Git, allowing teams to:

- Store code in the cloud
- Review each other's changes before merging
- Track bugs and feature requests with Issues
- Contribute to open-source projects

> **Key distinction:** Git is the tool. GitHub is the platform. Git can exist without GitHub, but GitHub uses Git under the hood.

### 🌐 What GitHub Adds

| Git (Local) | GitHub (Remote) |
|---|---|
| Runs on your machine | Hosted in the cloud |
| Tracks history locally | Shares history with a team |
| No account needed | Requires an account |
| Command-line only | Web UI + command-line |

### 🔑 Key GitHub Concepts

- **Remote** — A version of your repository hosted online (e.g., on GitHub)
- **Fork** — Your own personal copy of someone else's repository on GitHub
- **Clone** — Downloading a remote repository to your local machine
- **Push** — Uploading your local commits to a remote repository
- **Pull Request (PR)** — A request to merge your changes into another branch or repo; used for code review and collaboration

### 🔁 The GitHub Collaboration Flow

```
Fork repo  →  Clone to local  →  Make changes  →  Push  →  Open Pull Request
```

---

## Section 4 — Hands-On Lab

### 🎯 Your Goal

You will fork this repository, make a personal change, and submit a pull request — simulating a real open-source contribution workflow. By the end, your name will be part of this repo's history!

---

### ✅ Before You Start

Make sure you have the following ready:

- [ ] A [GitHub account](https://github.com/join) — you likely already have one if you're here!
- [ ] Git installed on your machine (`git --version` to check)
- [ ] A terminal open (Terminal on Mac/Linux, Git Bash or Command Prompt on Windows)
- [ ] Git configured with your name and email (see Section 2 above)

---

### Step 1 — Fork the Repository

A **fork** creates your own copy of a repository under your GitHub account.

1. Go to: **[https://github.com/Bakari-K/gittutorial](https://github.com/Bakari-K/gittutorial)**
2. Click the **"Fork"** button in the top-right corner
3. GitHub will create a copy at `https://github.com/YOUR-USERNAME/gittutorial`

> You now have your own version of the repo that you can freely modify without affecting the original.

---

### Step 2 — Clone the Repository

**Cloning** downloads your forked repository to your local machine.

In your terminal, run:

```bash
git clone https://github.com/YOUR-USERNAME/gittutorial.git
```

> Replace `YOUR-USERNAME` with your actual GitHub username.

Then navigate into the project folder:

```bash
cd gittutorial
```

Confirm you're inside the repo:

**Mac/Linux:**
```bash
ls
```

**Windows:**
```bash
dir
```

You should see `README.md` listed.

---

### Step 3 — Create Your Text File

Create a `.txt` file named after yourself. This represents your personal contribution to the project.

**Mac/Linux:**
```bash
touch YourName.txt
```

**Windows (Git Bash or PowerShell):**
```bash
echo "" > YourName.txt
```

> Replace `YourName` with your actual first and last name, no spaces (e.g., `JordanSmith.txt`).

You can optionally add content to the file:

```bash
echo "Hello! My name is Jordan Smith and this is my first Git contribution." > YourName.txt
```

---

### Step 4 — Stage Your Changes

**Staging** tells Git which changes you want to include in your next commit.

Add your new file to the staging area:

```bash
git add YourName.txt
```

To stage all changes at once (useful in general practice):

```bash
git add .
```

Verify what's staged:

```bash
git status
```

You should see your file listed under *"Changes to be committed"*.

---

### Step 5 — Commit Your Changes

A **commit** saves a snapshot of your staged changes with a descriptive message.

```bash
git commit -m "Add YourName.txt"
```

> Replace `YourName` accordingly. Keep commit messages short and descriptive — they're part of the project's permanent history.

Confirm your commit was recorded:

```bash
git log --oneline
```

You should see your commit at the top of the list.

---

### Step 6 — Push to GitHub

**Pushing** uploads your local commits to your forked repository on GitHub.

```bash
git push origin main
```

> If your default branch is named `master` instead of `main`, use `git push origin master`.

Go to `https://github.com/YOUR-USERNAME/gittutorial` in your browser and refresh — your new file should appear!

---

### Step 7 — Open a Pull Request

A **pull request (PR)** proposes merging your changes into the original repository. This is how open-source contributions work.

1. Go to your fork on GitHub: `https://github.com/YOUR-USERNAME/gittutorial`
2. Click the **"Contribute"** button → **"Open pull request"**
3. Confirm that:
   - **Base repository:** `Bakari-K/gittutorial` | **Base:** `main`
   - **Head repository:** `YOUR-USERNAME/gittutorial` | **Compare:** `main`
4. Add a title: `Add YourName.txt`
5. Optionally write a short description
6. Click **"Create pull request"**

🎉 **You just made your first open-source-style contribution!**

---

## 🧠 Command Reference Sheet

| Command | What It Does |
|---|---|
| `git --version` | Check that Git is installed |
| `git config --global user.name "Name"` | Set your Git username |
| `git config --global user.email "email"` | Set your Git email |
| `git clone <url>` | Copy a remote repo to your machine |
| `git status` | See the current state of your working directory |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all changed files |
| `git commit -m "message"` | Save a snapshot with a message |
| `git log --oneline` | View commit history (condensed) |
| `git push origin main` | Upload commits to your remote repo |

---

## 🔗 Resources

Want to keep learning after the workshop? Here are some great places to continue:

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com)
- [GitHub Skills (interactive courses)](https://skills.github.com)
- [Oh My Git! (Git learning game)](https://ohmygit.org)
- [Visualizing Git](https://git-school.github.io/visualizing-git/)

---

*UF NSBE Gator Chapter — Hacktivist Workshop Series*
