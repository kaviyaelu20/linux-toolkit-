
#  Linux Toolkit

A beginner-friendly collection of Linux Bash scripts developed as part of my 15-Day Tech Streak.

##  Project Overview

Linux Toolkit is a collection of three automation scripts that demonstrate basic Linux commands, file management, text processing and Bash scripting.

##  Features

### 1. Backup Script (backup.sh)
- Creates compressed backups of folders.
- Uses date-based filenames.
- Checks whether the source directory exists.

### 2. Log Analyzer (log-analyzer.sh)
- Searches for ERROR messages in log files.
- Counts repeated error messages.
- Displays the top five frequent errors.
- Saves the results in a report file.

### 3. File Organizer (file-organizer.sh)
- Organizes files based on extensions.
- Creates separate folders for Images, Documents, Videos and Others.
- Automatically moves files into the correct folders.

##  Technologies Used

- Linux
- Bash Scripting
- GitHub Codespaces

##  Project Structure

linux-toolkit/
│
├── backup.sh
├── log-analyzer.sh
├── file-organizer.sh
├── app.log
├── README.md
└── practice/

##  How to Run

Give execution permission:

chmod +x backup.sh log-analyzer.sh file-organizer.sh

Run the backup script:

./backup.sh practice

Run the log analyzer:

./log-analyzer.sh app.log

Run the file organizer:

./file-organizer.sh

##  Learning Outcomes

- Understanding Linux terminal commands.
- Creating and managing files and directories.
- Using pipes and redirection.
- Searching text using grep.
- Understanding file permissions.
- Writing and executing Bash scripts.

##  Author

Kaviya E

Created as part of the 15-Day Tech Streak.
