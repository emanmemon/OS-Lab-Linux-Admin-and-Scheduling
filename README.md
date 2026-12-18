# Operating Systems (Lab): Linux Administration, CPU Scheduling & Process Management

![Linux](https://img.shields.io/badge/Environment-Linux%20(Ubuntu%20%2F%20WebTerm)-FCC624?style=flat&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white)
![Python](https://img.shields.io/badge/Verifier-Python%203-3776AB?style=flat&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)

A complete, open-ended **Operating Systems Lab** portfolio demonstrating hands-on Linux system administration, user/permission management, disk & mount inspection, process priority control, and CPU scheduling analysis (FCFS & Non-Preemptive SJF).

---

## Student Information

| Field | Details |
| :--- | :--- |
| **Student Name** | Eman Habib |
| **Registration Number** | `242201039` |
| **Course** | Operating Systems (Lab) |
| **Lab Type** | Open-Ended Practice Lab |
| **Environment** | Linux Terminal (`WebTerm` / Ubuntu) |

---

## Repository Structure

```text
├── README.md                                       # Project documentation & lab summary
├── OS_Lab_Report_Eman_Habib_242201039.pdf          # Final compiled lab report (PDF)
├── Task4_CPU_Scheduling_Verifier.py                # Python script to verify FCFS & SJF metrics
└── screenshots/                                    # Terminal execution proofs (Tasks 1–3, 5–6)
```

---

## Lab Tasks Overview

### Task 1: Building & Managing a Project Workspace
* **Skills:** `pwd`, `ls -la`, `mkdir -p`, `echo`, `printf`, `cat`, `>>`, `cp`, `mv`, `find`, `wc`
* **Summary:** Built the `Project_Hub` workspace (`Design`, `Backend`, `Testing`, `Docs`), created sample files using multiple methods, appended records without overwriting, created `.bak` backups, moved/renamed files, and verified counts using `wc`.

### Task 2: Searching, Text Processing & Verification
* **Skills:** `grep -rnH`, `head`, `tail`, `touch`, `find -empty`, `ls -lhS`, `ls -R`
* **Summary:** Queried patterns across all `.txt` files with filenames and line numbers, inspected file headers/trailers, identified empty and largest files, and verified the recursive directory hierarchy.

### Task 3: Users, Groups, Permissions & Ownership
* **Skills:** `id`, `groups`, `groupadd`, `usermod -aG`, `getent`, `chmod`, `chgrp`, `ls -lR`
* **Summary:** Created the `devteam` group, updated user group membership, applied and verified directory (`750`) and file (`600`, `644`, `400`, `755`) permissions, and updated group ownership on project files.

| Octal Mode | Symbolic (`rwx`) | Owner | Group | Others |
| :---: | :---: | :--- | :--- | :--- |
| `750` (Dir) | `rwxr-x---` | Read, Write, Enter (`cd`) | Read, Enter (`cd`) | No access |
| `600` (File) | `rw-------` | Read, Write | No access | No access |
| `644` (File) | `rw-r--r--` | Read, Write | Read only | Read only |
| `400` (File) | `r--------` | Read only | No access | No access |
| `755` (File) | `rwxr-xr-x` | Read, Write, Execute | Read, Execute | Read, Execute |

---

### Task 4: CPU Scheduling (FCFS & Non-Preemptive SJF)
Evaluated **Completion Time (CT)**, **Turnaround Time (TAT = CT - AT)**, and **Waiting Time (WT = TAT - BT)** across three process workloads:

| Workload | Algorithm | Execution Order | Avg TAT | Avg WT | Conclusion |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Practice Set A** | FCFS | `P1 → P2 → P3 → P4 → P5 → P6` | `10.67` | `6.83` | Higher wait due to convoy effect |
| **Practice Set A** | **Non-Preemptive SJF** | `P1 → P3 → P5 → P6 → P2 → P4` | **`8.17`** | **`4.33`** | **Better** (reduces Avg WT by `2.50`) |
| **Practice Set B** | FCFS | `P1 → P2 → P3 → P4 → P5` | `10.80` | `6.80` | Higher wait |
| **Practice Set B** | **Non-Preemptive SJF** | `P1 → P4 → P2 → P3 → P5` | **`9.80`** | **`5.80`** | **Better** (reduces Avg WT by `1.00`) |
| **Practice Set C** *(Custom)* | FCFS | `IDLE → P1 → P2 → P3 → P4 → P5` | `7.80` | `4.40` | Includes initial CPU idle (`0–2`) |
| **Practice Set C** *(Custom)* | **Non-Preemptive SJF** | `IDLE → P1 → P3 → P2 → P4 → P5` | **`7.60`** | **`4.20`** | **Better** (tie on `BT=3` broken by AT) |

---

### Task 5: Disks, Partitions, File Systems & Mounts
* **Skills:** `lsblk`, `df -hT`, `mount`, `findmnt`
* **Summary:** Inspected disk partitions (`sda`, `sda1`, `sda14`, `sda15`, `sda16`), verified file-system types (`ext4`, `vfat`, `tmpfs`), identified highest disk utilization (`/dev/sda1` at `27%` on `/`), and confirmed read-write (`rw`) mount options.

### Task 6: Process Monitoring & Priority Control
* **Skills:** `ps -ef`, `ps aux`, `pgrep`, `nice`, `renice`, `kill`, `pkill`
* **Summary:** Identified top memory-consuming processes, launched background jobs, adjusted scheduling priority via `renice -n 10` (`PRI` shifted from `19` to `9`), compared dual processes at `NI=0` vs. `NI=15`, and cleanly terminated processes.

### Task 7: Operating Systems Concept Check
Documented concise, technical answers to **30 core OS questions** covering Linux file systems, permissions, user management, CPU scheduling anomalies (convoy effect & starvation), storage mounting/UUIDs, and process states/signals (`SIGTERM` vs. `SIGKILL`).

---

## How to Run the Scheduling Verifier

```bash
python3 Task4_CPU_Scheduling_Verifier.py
```

---

## Author
**Eman Habib** (`242201039`)
