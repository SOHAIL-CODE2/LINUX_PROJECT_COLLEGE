# Linux System Administration & Automation Toolkit (`SECSE002`)

![Bash](https://img.shields.io/badge/Language-GNU%20Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Ubuntu%20%7C%20WSL2-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Course](https://img.shields.io/badge/Course-SECSE002%20Capstone-0F294A?style=flat-square)

## Student & Course Information
* **Student Name:** Md Sohail
* **Roll Number:** `2601940068`
* **Program:** Master of Computer Applications — MCA (AI & ML), Semester I
* **Institution:** K.R. Mangalam University
* **Course Title:** Linux System & Shell Scripting Lab (`SECSE002`)
* **Academic Year:** 2026–27

---

## 1. Project Overview
The **Linux System Administration & Automation Toolkit** is a modular, menu-driven command-line administration suite built in Bash. Instead of running disconnected system commands manually, administrators can launch a single interactive dashboard (`dashboard.sh`) to execute compressed backups, verify restorations, monitor real-time CPU/memory/disk health, parse system logs, inspect running processes and services, and perform safe sandboxed maintenance with automated audit trails.

---

## 2. Project Directory Structure

```text
Linux_Admin_Toolkit/
├── dashboard.sh          # Module 05: Main integrated menu interface (Options 1–10)
├── backup.sh             # Module 01: Compressed .tar.gz backup & SHA-256 verified restore
├── monitor.sh            # Module 02A: Live /proc/stat CPU, memory, disk & uptime monitor
├── log_analyzer.sh       # Module 02B: Case-insensitive ERROR/WARNING log parser
├── process_monitor.sh    # Module 03: Top-5 process ranker, service checker & disk analyzer
├── maintenance.sh        # Module 04: Safe dry-run temp cleanup, log archiving & syntax check
├── sample_data/          # Pre-configured safe test datasets & sample logs
│   ├── StudentFiles/     # Sample directory (notes.txt, students.csv, config.cfg)
│   ├── temp_demo/        # Sandboxed folder containing 4 dummy .tmp files for cleanup
│   ├── sample_log.txt    # Sample log containing INFO, WARNING, and ERROR entries
│   └── empty_log.txt     # Zero-byte log file for boundary condition testing
├── backups/              # Output directory for timestamped .tar.gz archives & .sha256 digests
├── restored/             # Isolated extraction directories to prevent source file overwrites
├── reports/              # Timestamped analytical, maintenance, and consolidated reports
├── logs/                 # Unified activity audit log (backup_activity.log)
└── README.md             # Project documentation & execution instructions
```

---

## 3. Prerequisites & Environment
* **Operating System:** Ubuntu / Debian Linux or Windows Subsystem for Linux (WSL2)
* **Shell:** GNU Bash (`4.0` or higher)
* **Standard Utilities Required:** `tar`, `gzip`, `sha256sum`, `ps`, `free`, `df`, `du`, `grep`, `awk`, `sed`, `find`, `sort`, `date`, `tee`

---

## 4. Setup & Execution Instructions

### Step 1: Clone or Extract the Repository
```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Linux_Admin_Toolkit
```

### Step 2: Grant Execute Permissions
```bash
chmod +x *.sh
```

### Step 3: Launch the Integrated Toolkit
```bash
./dashboard.sh
```
*(Alternatively, run `bash dashboard.sh`)*

---

## 5. Module Descriptions & Expected Inputs

| Menu Option | Script File | Module & Description | Expected Inputs | Generated Output |
| :--- | :--- | :--- | :--- | :--- |
| **1. File Backup** | `backup.sh` | Creates a timestamped `.tar.gz` archive and `.sha256` checksum after validating source readability. | Source folder path (Press `Enter` for `sample_data/StudentFiles`) & destination folder. | Archive in `backups/` + audit entry in `logs/backup_activity.log`. |
| **2. File Restoration** | `backup.sh` | Verifies archive integrity (`tar -tzf`) and extracts contents into an isolated timestamped directory. | Selection number from listed backups or custom `.tar.gz` path. | Restored files in `restored/restore_YYYYMMDD_HHMMSS/`. |
| **3. System Monitoring Dashboard** | `monitor.sh` | Computes live CPU utilization via `/proc/stat`, RAM usage (`free -m`), root disk usage (`df -h`), and uptime. | None (runs automatically and evaluates 80% alert thresholds). | Formatted CLI dashboard showing `NORMAL` or `WARNING`. |
| **4. Log File Analysis** | `log_analyzer.sh` | Scans log files case-insensitively for `ERROR` and `WARNING` entries; safely handles 0-byte files. | Log file path (Press `Enter` for `sample_data/sample_log.txt`). | Timestamped summary report in `reports/log_analysis_*.txt`. |
| **5. Process & Service Monitoring** | `process_monitor.sh` | Lists top 5 CPU-consuming processes, searches processes by name, and checks `systemd`/SysV service states. | Process name (e.g., `bash`) and service name (e.g., `cron`). | Report saved to `reports/process_service_*.txt`. |
| **6. Disk Utilization Analysis** | `process_monitor.sh` | Audits mounted filesystem capacity (flagging ≥80% usage) and lists top 5 largest files/directories. | Target directory path to scan (Press `Enter` for project root). | Report saved to `reports/disk_analysis_*.txt`. |
| **7. Automated Maintenance** | `maintenance.sh` | Scans `sample_data/temp_demo/`, asks confirmation before cleanup, archives logs, and runs `bash -n`. | `[y/N]` confirmation prompt (supports `cron` flag for unattended runs). | Report saved to `reports/maintenance_*.txt`. |
| **8. Complete System Report** | `dashboard.sh` | Consolidates hardware/kernel info, memory, disk stats, top processes, and recent audit logs into one file. | None. | Master report in `reports/complete_system_report_*.txt`. |
| **9. View Saved Reports** | `dashboard.sh` | Lists all generated `.txt` reports in `reports/` and displays the selected file inside the terminal. | Report filename from the listed directory. | Displays full report content on screen. |
| **10. Exit** | `dashboard.sh` | Exits the menu loop cleanly with status code `0`. | Enter `10`. | Clean session termination. |

---

## 6. Automated Scheduling (`cron`)
To schedule automated maintenance daily at **2:00 AM**, add the following entry using `crontab -e`:

```cron
0 2 * * * /bin/bash /path/to/Linux_Admin_Toolkit/maintenance.sh cron >> /path/to/Linux_Admin_Toolkit/logs/cron_maint.log 2>&1
```

---

## 7. Safety & Validation Standards
* **Non-Destructive Cleanup:** `maintenance.sh` only scans `sample_data/temp_demo/` and requires explicit `y` confirmation in interactive mode.
* **Isolated Restoration:** `backup.sh` extracts archives into a fresh subdirectory inside `restored/` rather than overwriting live source directories.
* **Syntax Verification:** All scripts pass `bash -n *.sh` static syntax checks with zero errors.