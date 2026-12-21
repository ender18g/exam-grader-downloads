# ExamGrader Desktop

Download a self-contained app for grading PDF exams, managing rubrics, adding annotations, and exporting feedback. No Docker, development tools, database installation, account, or password is needed. Open the app and start working.

[Download the latest release](https://github.com/ender18g/exam-grader-downloads/releases/latest)

Choose the installer for your computer:

- **Apple Silicon Mac (M1 and newer):** the file ending in `-mac-arm64.dmg`
- **Intel Mac:** the file ending in `-mac-x64.dmg`
- **Windows, 64-bit Intel/AMD:** the file ending in `-Windows-Setup-x64.exe`

Mac apps require macOS 13 or newer. Open the DMG and drag ExamGrader into Applications. On Windows, run the Setup executable.

Each new installation starts with an empty workspace. Your exams, students, and grades stay in the app's local data folder. Updating the app preserves that folder. This desktop workspace is independent of any existing Docker installation.

Use **File → Show Data Folder** to find your data. For a backup, finish saving, quit the app, and copy the entire folder somewhere safe. Restore backups to the same location while the app is closed.

These builds do not have publisher certificates or Apple notarization, so operating-system security prompts may appear. Managed computers may require IT approval. All three packaged apps passed database, grading, export, and restart tests on native Apple Silicon, Intel Mac, and Windows build runners.

This repository contains downloads and instructions only. It does not contain the application's source repository, development history, credentials, or user databases.
