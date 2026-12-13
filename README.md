# resume + CV

---
[![resume last release](https://img.shields.io/github/release-date/pjorgens/resume?logo=github&label=Last%20Release)](https://github.com/phjorgen/resume/releases)
[![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/pjorgens/resume/ci.yml?logo=github&label=CI)](https://github.com/phjorgen/resume/actions/workflows/ci.yml)

# Deployment
Deployment is automated by [GitHub Actions](https://github.com/pjorgens/resume/actions).
- Pushes to `main` trigger a new release of the [latest resume ](https://github.com/pjorgens/resume/releases/tag/latest), available in several formats.
  | Artifact               | Link                                                                          | Mirror                                         |
  | ---------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------- |
  | resume                 | <https://pjorgens.github.io/resume/resume.html>                               | <https://pjorgens.github.io/resume/>           |
  | resume, Embedded       | <https://pjorgens.github.io/resume/resume-embed.html>                         | <https://pjorgens.github.io/resume/embed.html> |
  | resume, Download       | <https://github.com/pjorgens/resume/releases/download/latest/resume.pdf>      |                                                |
- Manually pushed [releases](https://github.com/phjorgen/resume/releases) also trigger workflows to upload artifacts.

# 🔧 Building
## Dependencies
- [TeXLive, full](https://www.tug.org/texlive/)
- [TeXLive, fonts-extra](https://packages.debian.org/sid/texlive-fonts-extra)
- [Make](https://www.gnu.org/software/make/)
- [j2cli](https://github.com/kolypto/j2cli)
## Commands
- **Install dependencies**;
  ```bash
  sudo apt-get update -y
  sudo apt upgrade -y
  sudo apt-get install latexmk texlive-xetex texlive-fonts-extra -y
  ```
- **Build the resume**:
  ```bash
  make resume
  ```
- **Build all**:
  ```bash
  make all
  ```
- **Purge all**:
  ```bash
  make clean
  ```
- **Open PDFs**:
  ```bash
  make open
  ```
