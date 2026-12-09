# Linux-Journey
Full journey of learning linux to building projects.

## Linux Commands

1. `pwd` — Print the current working directory path
2. `cd ~` — Navigate to the home directory
3. `ls` — List files and directories in the current location
4. `mkdir company-app` — Create a new directory
5. `cd company-app` — Change into a specific directory
6. `touch app.log` — Create an empty file
7. `ls -l` — List files and directories with detailed permissions, size, and timestamps
8. `rmdir company-app` — Remove an empty directory
9. `rm -r company-app` — Recursively remove a directory and all its contents
10. `exit` — Close the current terminal session
11. `rm -r my-first-folder/*` — Delete all files and subdirectories inside a folder while keeping the folder itself
12. `rm Shop/Sales` — Delete a specific file inside a directory
13. `rm Shop/*` — Delete all files inside a directory at once
14. `df -h` — Display available and used disk space in human-readable format
15. `free -h` — Display system memory (RAM) usage in human-readable format
16. `echo "Server started successfully" >> app.log` — Append a line of text to the end of a file
17. `cat app.log` — Display the entire contents of a file
18. `tail app.log` — Display the last 10 lines of a file
19. `tail -f app.log` — Monitor a log file in real time as new lines are added
20. `cp app.log app.log.bak` — Create a backup copy of a file

## Day 2 — Bash Scripting & Automated Logging
- Learned how the **shebang (`#!/bin/bash`)** tells Linux which interpreter to use to execute a script.
- Built and ran my first executable automation script (`deploy.sh`) using `chmod +x` and `./deploy.sh`.
- Understood how automation simplifies repetitive tasks and why maintaining persistent records matters in real-world deployments.
- Created my first log file (`deployement.log`) and used the append operator (`>>`) to record deployment history without overwriting previous entries.

## Day 3 - Learning more commands
- 
