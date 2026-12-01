# Lab 1 — GitHub Configuration & Wireless Toolkit Setup

**Course:** IT 375 — Wireless Network Administration
**Week:** 2 — GitHub Configuration & Wireless Tooling Setup
**Points:** 75 points
**Submission:** Upload your screen-recording video (`.wmv`) and required files via Canvas

> **Objectives & Outcomes:** Refer to the course syllabus (distributed via the course Google Shared Drive) for course objectives and grading criteria.
>
> This lab aligns to the Week 2 slide deck: *IT375 — Week 2 — GitHub Configuration & Wireless Tooling Setup*.

---

## Lab Overview

Your GitHub environment and wireless toolkit are the foundation for every lab, midterm, and final in IT 375. Before you can submit any work, you must have:

1. A properly configured GitHub.com account (with 2FA).
2. Access to both the **course reference repo** (public) and the **student upload org repo** (private, invite-only).
3. **GitHub Desktop** installed, signed in, and verified.
4. The wireless toolchain installed: **Wireshark**, **Cisco Packet Tracer**, and one **WLAN scanner**.
5. A working push/pull cycle so your commits are correctly attributed and end up in the right repo.

**Key course repositories:**

| Repo | Purpose | Link |
|------|---------|------|
| Course Reference (public) | Lab instructions, midterm, final, syllabus | https://github.com/acloudsecninja/emu-it-375-course |
| Student Upload (private) | Your assignment submissions via PR | https://github.com/acloudsecninja-emu-org/emu-it-375-winter-2026 |

---

## Prerequisites

Before starting this lab, ensure you have:

- [ ] A working computer running Windows 10/11 (see the Week 1 Technology Requirements slides)
- [ ] Minimum 8 GB RAM and 30 GB free disk space (16 GB RAM recommended)
- [ ] Screen recording software installed (e.g., https://www.freescreenrecording.com) with `.wmv` export
- [ ] Your EMU email address accessible
- [ ] You have received (and accepted) the GitHub organization invite from Professor Weber

> **IMPORTANT:** Never commit personal information, API keys, passwords, or any sensitive data to any GitHub repository. All work submitted to public repositories is visible to anyone on the internet. Use environment variables or GitHub Secrets for sensitive configuration.

> Linux (Ubuntu) and macOS are supported but instructor support may be limited. See Week 1 slides.

---

## Git Operations: GitHub Desktop

This course uses **GitHub Desktop** for all Git work — no command line required.

- Visual interface for all Git operations
- Easier pull request management
- Built-in conflict resolution
- See [Git Workflow Guide](../git-workflow-guide.md) for detailed steps

---

## Part 1 — Install & Verify GitHub Desktop

1. Download GitHub Desktop from https://desktop.github.com/
2. Run the installer and follow the prompts
3. Launch GitHub Desktop and sign in with your GitHub account
4. Configure your Git identity in **File → Options → Git**
5. Verify the install: open **Help → About GitHub Desktop** and confirm the version number displays

**Screenshot 1:** The GitHub Desktop **About** screen showing the version number.

---

## Part 2 — Create & Harden Your GitHub.com Account

1. Sign up at https://github.com with your **EMU email** (`@emich.edu`).
2. Choose a **professional username** — avoid random numbers or nicknames (this may appear on your resume).
3. Verify your email address.
4. **Enable Two-Factor Authentication (2FA)** immediately — required for organization membership.
   - `Settings → Password and Authentication → Enable 2FA` (use an authenticator app).
5. Accept the org invite you received from Professor Weber (check both your EMU email and the email tied to your GitHub account).

**Screenshot 2:** Your GitHub profile page showing your professional username.
**Screenshot 3:** `Settings → Password and Authentication` showing 2FA is **enabled**.

---

## Part 3 — Configure Your Local Git Identity

1. Open GitHub Desktop → **File → Options → Git**
2. Set **Name:** Your Full Name and **Email:** yourname@emich.edu
3. Click **Save**

**Screenshot 4:** The GitHub Desktop **Options → Git** settings screen showing your configured name and EMU email.

---

## Part 4 — Install the Wireless Toolkit

Install each tool and capture evidence that it runs.

### 4A — Wireshark

1. Download Wireshark from https://www.wireshark.org/download.html (Windows x64 installer).
2. Install with defaults (Npcap is installed automatically — required for capture).
3. Launch Wireshark and confirm your interfaces appear in the capture list.

**Screenshot 5:** Wireshark main window showing available capture interfaces.

### 4B — Cisco Packet Tracer

1. Create a free account at https://www.netacad.com (Cisco Networking Academy).
2. Download Packet Tracer for Windows and install.
3. Launch it, sign in, and open a blank workspace.

**Screenshot 6:** Packet Tracer open with a blank workspace (or the WRT300N / Access Point device dragged onto the canvas).

### 4C — WLAN Scanner (pick one)

Install **one** of the following free tools:

- **WiFi Analyzer** (Microsoft Store — simplest on Windows)
- **NetSpot** (free tier — https://www.netspotapp.com)
- **inSSIDer** (if available to you)
- **Acrylic Wi-Fi Home** (free tier)
- On Linux: `iw list`, `nmcli dev wifi`, or `wavemon`

Run a scan of **your own** wireless environment. Record: visible SSIDs, channels used, bands (2.4/5/6 GHz), and approximate signal strengths.

**Screenshot 7:** Your WLAN scanner output showing discovered SSIDs and channels.

> **Legal note:** Scanning and listing broadcast SSIDs of nearby networks with these tools is standard practice, but all *hands-on* exercises in this course (association, capture, injection) must be performed only on networks you own or have written permission to test. See the syllabus Wireless Lab Ethics section.

---

## Part 5 — Clone Both Course Repositories

### 5A — Clone the public reference repo

1. In GitHub Desktop: **File → Clone Repository → URL tab**
2. Enter: `https://github.com/acloudsecninja/emu-it-375-course.git`
3. Choose a local path and click **Clone**

### 5B — Clone the private student upload repo

1. **File → Clone Repository → URL tab**
2. Enter: `https://github.com/acloudsecninja-emu-org/emu-it-375-winter-2026.git`
3. Choose a local path and click **Clone**
4. Verify the remote: **Repository → Repository Settings → Remote** should show the student upload repo URL for fetch and push.

**Screenshot 8:** Both cloned directories listed on disk plus the GitHub Desktop **Repository Settings → Remote** screen.

---

## Part 6 — First Branch, Commit & Pull Request

Perform these steps on the **student upload repo**:

1. Create a branch named `lab1-<your-username>` (GitHub Desktop: **Current Branch → New Branch**).
2. Create a `Lab1/README.md` file answering in 3–5 sentences: *"What wireless network do you use daily, and what would you guess is its biggest weakness?"*
3. Commit with the message `"Lab 1: toolkit setup and initial submission"` and push your branch.
4. Open a **pull request** from your branch back to `main`.

**Screenshot 9:** The open pull request page in GitHub showing your `Lab1/` folder.

> Never push directly to `main`. Always work on a branch and open a PR — this is a course-graded workflow.

---

## Part 7 — Push Your Lab 1 Screenshots

Commit all screenshots to `Lab1/screenshots/` in the student upload repo on your branch. Name them descriptively:

- `01-github-desktop-about.png`
- `02-github-profile.png`
- `03-2fa-enabled.png`
- `04-git-config-list.png`
- `05-wireshark-interfaces.png`
- `06-packet-tracer.png`
- `07-wlan-scan.png`
- `08-both-repos-cloned.png`
- `09-pull-request-opened.png`

**Validation Check:** Navigate to your PR on GitHub — every screenshot should be visible in `Lab1/screenshots/`.

---

## Part 8 — Record Your Video Walkthrough

Using your screen recording software, record a single video demonstrating:

1. GitHub Desktop installed — the **About** screen showing the version.
2. Your GitHub profile with 2FA enabled.
3. The GitHub Desktop **Options → Git** settings showing your correct name and EMU email.
4. Wireshark, Packet Tracer, and your WLAN scanner each launching and running.
5. Your WLAN scan results — name the bands and channels you observed.
6. Both course repos cloned locally, with the remote URL verified in **Repository Settings**.
7. Your open pull request in the student upload repo with `Lab1/` visible.
8. A short verbal walkthrough of what each step accomplished.

> **Critical:** Export your video in `.wmv` (or `.mp4`) format. Files in any other format cannot be graded.

---

## Submission Requirements

Submit the following to Canvas by the due date:

| Item | Format | Required |
|------|--------|----------|
| Video walkthrough | `.wmv` / `.mp4` | Yes |
| Screenshots (in `Lab1/screenshots/`) | `.png` / `.jpg` | Yes |
| `Lab1/README.md` written response | `.md` | Yes |
| Pull request link (student upload repo) | URL | Yes |

---

## Tips & Resources

- **Git Workflow Guide:** [git-workflow-guide.md](../git-workflow-guide.md)
- **Course syllabus (source of truth for policies):** distributed via the course Google Shared Drive and Canvas
- **Course reference repo:** https://github.com/acloudsecninja/emu-it-375-course
- **Student upload repo:** https://github.com/acloudsecninja-emu-org/emu-it-375-winter-2026
- **Wireshark docs:** https://www.wireshark.org/docs/
- **GitHub Desktop docs:** https://docs.github.com/en/desktop
- Stuck? Post in the EMU IA Slack or email Professor Weber. Do not wait until class.

---

> **Reminder:** All work must be your own. AI-generated work is prohibited per syllabus. Refer to the syllabus for full course policies.
