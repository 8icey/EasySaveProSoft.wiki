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




# 🔄 Sequence Diagrams
This section documents the core user interactions and backend communications within EasySave 2.0, which is built with a WPF GUI and follows MVVM architecture.

## 1. 🗑️ Delete Backup Job
![seq1](https://github.com/user-attachments/assets/c94d2d7e-d919-4c53-bce8-d73614f5d50f)

Explanation
The user initiates a request to delete a backup job.

The BackupJobsViewModel forwards the request to the BackupManager.

After deletion, the UI is refreshed to reflect the updated job list.

## 2. 🚀 Run All Backup Jobs (with software check)

![seq2](https://github.com/user-attachments/assets/2d6b0988-bc90-41ae-8e02-cf244428f884)
Explanation

The user requests to run all backup jobs sequentially.

Before executing each job, the system checks whether any blocked software is currently running.

If such software is detected, the system halts execution and shows an alert.

Otherwise, each job is executed, and the UI displays the backup progress.

## 3. ▶️ Run One Backup Job (with software check)
![seq3](https://github.com/user-attachments/assets/5e3dcae4-e4a9-4915-8f4a-a4a33af4d23d)

Explanation
The user selects and executes a specific backup job.

The system checks for blocked software before proceeding.

If clear, the job executes and progress is shown in the UI.

If blocked software is detected, an alert is displayed and execution is cancelled.

## 4. ⚙️ Modify Encryption Extensions
![seq4](https://github.com/user-attachments/assets/f8c46981-fff2-4b79-bc0e-8f894541e0ff)

Explanation
The user accesses the settings interface to add or remove file extensions that should be encrypted during backups.

These preferences are saved using a JSON handler.

Upon saving, the system confirms the operation to the user.

## 5. 🔐 File Encryption in Backup Job
![seq5](https://github.com/user-attachments/assets/9d1c2b14-8d44-4181-a6fa-b67f7ce5f343)

Explanation
During job execution, each file is checked for eligible extensions.

Files matching the criteria are encrypted using an external CryptoService (e.g., CryptoSoft).

The user is notified once the encryption completes successfully.

# Class Diagram 

![bLPjJzim4FxUNv6FdKR_G3GX82qQg314A_WmJPMR727WsfNjz4NJ_llEiUFOJie67wZZUspVFVVSsHTI4Q7g3Htbb4YPN97ylTxUydNoUvJWtoIv9nj84wb4nKexjU2roE61gDV8i2IY13LaE6vn4xEv7jlfEP7AJ4w9Ge3-lwmsrZnfVhucimFajOBnbpJPyQgmipVoYT2gqBDhpgcTNR](https://github.com/user-attachments/assets/97f2f2f6-2780-443c-a01f-b8d1dbbe8565)


## 🔍 Summary of the Diagram
This class diagram illustrates the internal architecture of the EasySave 2.0 backup software. It highlights how the WPF-based front-end interacts with the core models and services developed originally in the console version (reused as libraries).

## 🔍 Summary of the Diagram
This class diagram illustrates the internal architecture of the EasySave 2.0 backup software. It highlights how the WPF-based front-end interacts with the core models and services developed originally in the console version (reused as libraries).

The system follows the MVVM (Model-View-ViewModel) architecture and integrates backup scheduling, encryption, extension filtering, progress feedback, and localization.


## 🧠 Models
BackupJob
Represents an individual backup task, supporting Full and Differential types. Handles validation, execution, and optional encryption for selected extensions.

BackupManager
Manages a collection of BackupJob instances, allowing addition, deletion, and sequential execution. Used by the ViewModel to coordinate logic.

CryptoService
Encrypts files using a defined method. Called during job execution when file extensions match.

Logger
Logs file activity (including encryption time) and errors.

JsonHandler
Loads and saves the list of backup jobs and encrypted extensions in JSON format.

## 🎯 ViewModels
BackupJobsViewModel
Core logic behind the BackupJobs UI. Binds job creation, deletion, execution, and live progress updates. Also integrates with the service layer (BackupManager, CryptoService).

SettingsViewModel
Handles the settings logic, including managing file extensions to encrypt and switching UI language.

MainViewModel
Switches between different views inside the main window (Settings, Backup Jobs).

## 🖱️ UI Controls
MainWindow
Main WPF container. Displays the sidebar and hosts either the BackupJobsView or SettingsView.

BackupJobsView
Visual interface for managing and executing backup jobs. Displays the list of jobs, creation inputs, and a progress bar.

SettingsView
Allows users to manage encrypted extensions and switch languages via dropdown.

## 🧩 Utility
RelayCommand
Implements ICommand interface for MVVM command bindings (e.g., CreateJob, ExecuteJob).

WpfLanguageService
Provides runtime translation of UI strings based on language selected. Notifies bindings to trigger updates.

## 🔁 Relationships
BackupJobsViewModel depends on BackupManager, RelayCommand, and BackupJob.

BackupManager aggregates multiple BackupJob instances.

BackupJob uses CryptoService, Logger, and reads the encryption settings via JsonHandler.

SettingsViewModel and SettingsView both interact with WpfLanguageService.

MainViewModel switches views (SettingsViewModel, BackupJobsViewModel).

MainWindow contains SettingsView and BackupJobsView.

## 📌 Noteworthy Enhancements in v2.0
UI Progress Feedback
Real-time updates with file size and estimated time during backup.

Encryption Control
Files are conditionally encrypted based on extension settings.

Language Switching
Seamless language updates without restarting the app.

Software Detection
Blocks backup execution if a defined application (e.g., Calculator) is running.