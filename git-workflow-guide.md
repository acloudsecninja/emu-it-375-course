# Git Workflow Guide: GitHub Desktop

**Course:** IT 375 — Wireless Network Administration  
**Purpose:** Complete guide for all Git operations using GitHub Desktop — no command line required.

## Philosophy

This course standardizes on **GitHub Desktop** for every Git operation:

- Graphical interface — no terminal commands needed
- Easier pull request management
- Built-in conflict resolution
- Works identically on Windows and macOS

> **CRITICAL SECURITY WARNING:** Never commit personal information, API keys, passwords, credentials, or any sensitive data to any GitHub repository. All work in public repositories is visible to anyone on the internet. Always review your changes before committing. GitHub's Secret scanning and push protection features help block accidental commits of secrets, but you must remain vigilant.

---

## Quick Reference: Common Operations

| Operation | GitHub Desktop |
|-----------|----------------|
| Clone repository | File → Clone Repository → Enter URL |
| Create branch | Current Branch dropdown → New Branch |
| Stage changes | Check files in "Changes" list |
| Commit changes | Enter message → Click "Commit" |
| Push changes | Push origin button |
| Pull changes | Fetch origin → Pull origin |
| Create Pull Request | Branch → Create Pull Request |

---

## Part 1 — Installation & Setup

1. Download GitHub Desktop from https://desktop.github.com/
2. Run the installer (Windows: `.exe`, macOS: `.dmg`)
3. Launch GitHub Desktop and sign in with your GitHub account
4. Configure your Git identity: **File → Options → Git** → Name and Email
5. Choose your default shell/editor under **File → Options → Integrations** (optional)

**Verify:** Help → About GitHub Desktop shows the version number.

---

## Part 2 — Git Identity Configuration

1. Open GitHub Desktop
2. Go to **File → Options** (Windows) or **GitHub Desktop → Preferences** (macOS)
3. Click **Git** in the sidebar
4. Set:
   - **Name:** Your Full Name
   - **Email:** yourname@emich.edu
5. Click **Save**

This identity is applied to every commit you make through GitHub Desktop.

---

## Part 3 — Cloning Course Repositories

### Clone Public Reference Repo
1. Click **File → Clone Repository**
2. Click the **URL** tab
3. Enter: `https://github.com/acloudsecninja/emu-it-375-course.git`
4. Choose a local path (e.g., `C:\Users\you\github-repos\`)
5. Click **Clone**

### Clone Private Student Upload Repo
1. Click **File → Clone Repository**
2. Click the **URL** tab
3. Enter: `https://github.com/acloudsecninja-emu-org/emu-it-375-winter-2026.git`
4. Choose a local path
5. Click **Clone**

**Verify remote:** Repository → Repository Settings → Remote — shows the fetch/push URLs.

---

## Part 4 — Branching Workflow

### Create a New Branch
1. Select the repository in GitHub Desktop
2. Click the **Current Branch** dropdown (top-left)
3. Click **New Branch**
4. Enter the branch name (e.g., `lab1-your-username`)
5. Click **Create Branch** — GitHub Desktop switches to it automatically

### Switch Between Branches
1. Click the **Current Branch** dropdown
2. Select the branch you want — GitHub Desktop updates your working directory

### View Branch History
- Click the **History** tab (left sidebar) to see commits on the current branch
- Click any commit to see its changes

---

## Part 5 — Making Changes & Committing

### Stage Changes
1. Edit files in your repository folder using any editor
2. Open GitHub Desktop → **Changes** tab (left sidebar)
3. Check the boxes next to files you want to include
4. Review the diff in the right panel before committing

### Commit
1. Enter a commit message in the summary field (e.g., "Lab 1: add screenshots")
2. (Optional) Add an extended description
3. Click **Commit to <branch-name>**

### Discard Changes
- Right-click a file in the Changes tab → **Discard Changes**

---

## Part 6 — Pushing Changes

1. Make sure you're on the correct branch (check Current Branch dropdown)
2. Click **Push origin** (top-right)
3. Wait for the push to complete

After committing, GitHub Desktop shows a **Push origin** banner — click it to push immediately, or push later.

---

## Part 7 — Pulling Changes & Syncing

1. Click **Fetch origin** (top-right)
2. If updates exist, click **Pull origin**
3. Resolve conflicts if any appear (see Conflict Resolution)

Use this before starting new work so you're always branching from the latest `main`.

---

## Part 8 — Creating Pull Requests

1. Make sure your branch is pushed to remote
2. Click **Branch → Create Pull Request**
3. GitHub Desktop opens your browser to the PR creation page
4. Fill in:
   - Title: descriptive PR title (e.g., "Lab 2: frame analysis submission")
   - Description: what the submission contains
5. Click **Create Pull Request**

View existing PRs via the **Branch** menu or on GitHub.com.

---

## Part 9 — Conflict Resolution

1. When pulling, GitHub Desktop alerts you to conflicts
2. Conflicted files show a warning icon in the Changes tab
3. Click a conflicted file to see the conflict markers
4. Choose **Use Your Changes**, **Use Their Changes**, or edit the file manually in your editor
5. After resolving all conflicts, click **Mark as Resolved** → **Continue Merge**
6. Push the resolved changes

---

## Part 10 — Checking Repository Status

- **Repository** menu — current repo info
- **Changes** tab — uncommitted changes
- **History** tab — commit history
- **Repository → Repository Settings** — remotes, ignored files

---

## Part 11 — Ignoring Files

1. Go to **Repository → Repository Settings**
2. Click **Ignored Files**
3. Add patterns (e.g., `*.log`, `Thumbs.db`, Packet Tracer autosaves)

Or right-click a file in the Changes tab → **Ignore** / **Ignore all .ext files**.

---

## Part 12 — Troubleshooting

**Can't connect to GitHub**
- Check internet connection
- Verify credentials: File → Options → Accounts → sign out and back in

**Push fails**
- Check you're on the correct branch
- Verify remote URL: Repository → Repository Settings → Remote
- Fetch/Pull first, then push

**Changes not showing**
- Confirm you're on the correct branch
- Verify you saved the file in the cloned repository folder

**Signed in to the wrong account**
- File → Options → Accounts → sign out, sign in with your EMU-linked account

---

## Part 13 — Best Practices (Course Workflow)

1. **Always work on branches** — never commit directly to `main`
2. **Branch naming:** `lab1-username`, `lab2-username`, etc.
3. **Commit messages:** be descriptive (e.g., "Lab 2: add frame analysis and screenshots")
4. **Fetch/pull before pushing** — avoid unnecessary conflicts
5. **Use PRs for submissions** — required for the grading workflow
6. **Keep commits atomic** — one logical change per commit
7. **Never commit sensitive data** — API keys, passwords, personal info

---

## Part 14 — Lab 1 Workflow Example

1. Clone both repos (Part 3)
2. Create branch: `lab1-your-username` (Part 4)
3. Add your `Lab1/README.md` and `Lab1/screenshots/` files
4. Changes tab → check files → commit message `"Lab 1: toolkit setup and initial submission"` → **Commit** → **Push origin**
5. **Branch → Create Pull Request** to submit

---

## Resources

- **GitHub Desktop:** https://docs.github.com/en/desktop
- **GitHub Flow:** https://docs.github.com/en/get-started/quickstart/github-flow
- **Course reference repo:** https://github.com/acloudsecninja/emu-it-375-course
- **Student upload repo:** https://github.com/acloudsecninja-emu-org/emu-it-375-winter-2026

**Stuck?** Post in the course Slack channel or email Professor Weber.
