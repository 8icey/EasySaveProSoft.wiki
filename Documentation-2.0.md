# Use Case Diagram
## 🔍 Summary of the Diagram:
Actor:

User: Interacts with all the system's use cases.

Main Use Cases:

Create Backup Job

Includes: Full Backup and Differential Backup

Run One Job

Run All Jobs

Generate Log File

Includes: Encryption Time Info

Generate Status File

Change Language

Encrypt Backup (CryptoSoft)

Use Graphical Interface (WPF)

Relationships:

<<include>> relationships indicate that:

Creating a backup job requires choosing either a full or differential backup.

Generating a log file includes details about encryption time.

![image](https://github.com/user-attachments/assets/b813e17b-351f-4a5c-90b5-145bc5699503)




 # Activity Diagram Explanation

This activity diagram represents the flow of user interactions and internal logic for EasySave 2.0, a WPF-based backup software with encryption and automation features.
![activity 2 0](https://github.com/user-attachments/assets/90e0dc32-72b4-435d-935f-68af48fada3f)

## 🎬 Entry Point
The application begins by launching the WPF interface and displaying the main menu.

Menu options include:

Create Backup Job

Run One Backup

Run All Backups

Delete Backup Job

Settings

Exit

## ⚙️ Settings Option
When the user selects Settings, they can:

Choose the interface language (English or French)

Add or remove file extensions to be encrypted via CryptoSoft

Apply changes and return to the menu

## 📁 Create Backup Job
The user inputs:

Job name

Source and destination paths

Backup type (Full or Differential)

Input is validated

The job is added to the job list (unlimited in version 2.0)

Control returns to the menu

## 🔁 Run One Backup
User selects a job

If the job exists:

The software checks for blocked applications

If a blocked app is detected → execution is cancelled

Otherwise:

The selected job is executed

Each file is scanned for matching encryption extensions

Matching files are encrypted using CryptoSoft

The encryption time is logged

The status file is updated

If the job does not exist, an error message is shown

## 🔄 Run All Backups
If jobs exist:

The app loops through each job

Before each backup, it checks for blocked software

If detected, it stops after finishing the current job

Otherwise:

Performs the same actions as in "Run One Backup"

Encrypts and logs each file

Updates status

If no jobs exist, the user is informed

## ❌ Delete Backup Job
User selects a job to delete

If it exists, it is removed from the list and the updated list is shown

If not, a "Job Not Found" message is displayed

## 🚪 Exit
Ends the application loop

## 📝 Log & Status
Every backup logs:

File name, source, destination

Backup time

Encryption time (or 0 if not encrypted)

Status is recorded for tracking progress and resuming jobs

## 🔐 Special Logic Notes
CryptoSoft is used to encrypt files based on extensions defined in Settings.

The software checks for any blocked programs (e.g., Calculator) and stops execution if detected.

Sequential backup jobs respect block conditions to avoid conflict with user environments.

