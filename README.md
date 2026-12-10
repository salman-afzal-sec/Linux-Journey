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


## Day 3: Bash Scripting, Environment Configs, Disk Checks & Log Searching

21. `mv me.log archived` – Move a file into an existing directory (or rename it)
22. `echo 'echo "Deploying v1.0..."' > deploy.sh` – Overwrite `deploy.sh` with a command that prints a deployment message when executed
23. `chmod +x deploy.sh` – Add execute permission so `deploy.sh` can be run directly
24. `chmod -x deploy.sh` – Remove execute permission from `deploy.sh`
25. `./deploy.sh` – Execute the `deploy.sh` script from the current directory
26. `echo 'whoami' >> deploy.sh` – Append a `whoami` command to `deploy.sh`
27. `echo 'date' >> deploy.sh` – Append a `date` command to `deploy.sh`
28. `Shebang (#!...)` – First-line script header telling the system which interpreter runs the file
29. `#!/bin/bash` – Bash shebang specifying `/bin/bash` as the script interpreter
30. `df -h | grep "/"` – Filter human-readable disk usage output to show root/mount lines matching `/`
31. `df -hT` – Display human-readable disk space along with filesystem types
32. `df -h --total` – Display human-readable disk space with a total summary row at the bottom
33. `grep -i "word" app.log` – Search for a word in `app.log` case-insensitively
34. `grep -ir "home" ~/Salman-life` – Recursively search for `"home"` across directories case-insensitively
35. `grep -in "lorem" app.log` – Search for `"lorem"` case-insensitively and show matching line numbers
36. `grep -rin "hello" ~/Salman-life` – Recursively search for `"hello"` case-insensitively with line numbers
37. `tail -n 5 deployment.log` – Display the last 5 lines of `deployment.log`
38. `echo "Deploying app..."` – Print a status message to standard output (double quotes allow variable expansion)
39. `echo 'echo "Deploying app..."' >> deploy.sh` – Append an `echo` statement to `deploy.sh` using single quotes for literal text
40. `touch config.env` – Create an empty `config.env` configuration file
41. `source config.env` – Load variables from `config.env` into the current shell session
42. `echo $APP_ENV` – Print the value of the `APP_ENV` environment variable
43. `>` (Single redirect) – Overwrite target file contents with new output (replaces existing data)
44. `>>` (Double redirect) – Append new output to the end of a file while keeping existing content

## Day 4: Process Monitoring, Job Control, Signals & System Load

45. `ps aux | grep <name>` - List all running processes and filter results matching `<name>`
46. `top` - Launch interactive real-time process and resource monitor
47. `htop` - Launch interactive, visual process viewer
48. `fg` - Bring a background job back into the foreground
49. `kill %1` - Terminate background job number `1`
50. `kill <PID>` - Send graceful termination signal (`SIGTERM`) to a process by its PID
51. `ps aux | grep sleep` - Filter running processes to find active `sleep` commands
52. `pgrep word` - Find and display PIDs of processes matching `word`
53. `kill -9 <PID>` - Force-kill (`SIGKILL`) an unresponsive process by its PID
54. `top -bn1` - Capture a single plain-text snapshot of `top` in batch mode
55. `head -n 15` - Display the first 15 lines of output
56. `uptime` - Show how long the system/session has been running, active users, and load averages
57. `us (User Space)` - Percentage of CPU used by user applications and scripts
58. `sy (System / Kernel Space)` - Percentage of CPU used by the Linux kernel
59. `id (Idle)` - Percentage of CPU currently free/idle
60. `top -bn1 | tail -n 3` - Capture a single plain-text `top` snapshot and view the last 3 lines

