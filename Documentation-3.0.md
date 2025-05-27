# 🚀 EasySave Version 3.0 – Feature Overview

## 🔄 Description of New Features

Version 3.0 introduces a major evolution of the EasySave backup software, focused on performance, control, and flexibility. The following improvements and features have been added:

### 1. 🔁 Parallel Backups
Backup jobs now execute in **parallel**, replacing the old sequential or optional concurrent execution models.

### 2. 🗂 Priority File Management
Files with user-defined **priority extensions** are always backed up first across all jobs. No non-priority file is transferred while any priority file is still pending.

### 3. 🚫 Large File Transfer Limitation
To avoid **bandwidth saturation**, two large files (size > *n* kB) cannot be transferred simultaneously. This threshold is configurable.

- Smaller files may still transfer in parallel.
- The priority file rule still applies.

### 4. 🎛 Real-Time Job Interaction
Each backup job can now be **paused**, **resumed**, or **stopped**:
- **Pause** occurs after the current file finishes.
- **Stop** interrupts immediately.
- Progress (in %) is updated in real time for each job.

### 5. 🧠 Blocked Software Detection
If predefined software (e.g., Calculator) is detected running:
- All ongoing file transfers are temporarily **paused**.
- Resumed automatically once the blocked application is closed.

### 6. 🌐 Remote Console
A new **remote monitoring console** allows users to:
- Track backup job progress in real time.
- Issue commands (Pause / Resume / Stop) remotely.

✅ Built with **WPF** and **.NET Core** using **socket communication**.

### 7. 🔐 Single-Instance Application
The application enforces a **single instance** per machine to prevent conflicts or data corruption.

### 8. 🌐 Network Load Monitoring
If network traffic exceeds a threshold:
- The number of parallel backup jobs is **automatically reduced**.
- Helps avoid congestion and maintain performance.

---

## 📊 Version Comparison Table

| **Function**                                   | **Version 1.0**     | **Version 1.1**     | **Version 2.0**     | **Version 3.0**                        |
|------------------------------------------------|----------------------|----------------------|----------------------|----------------------------------------|
| Graphical user interface                        | Console              | Console              | WPF                  | WPF                                    |
| Multi-language                                  | English and French   | English and French   | English and French   | English and French                     |
| Backup jobs                                     | Limited to 5         | Limited to 5         | Unlimited            | Unlimited                              |
| Daily log file                                  | JSON only            | JSON, XML            | JSON, XML            | JSON, XML + encryption time            |
| Pause/resume individual jobs                    | No                   | No                   | No                   | Yes                                    |
| Status file                                     | Yes                  | Yes                  | Yes                  | Yes                                    |
| Type of backup operation                        | Concurrent/Sequential| Concurrent/Sequential| Concurrent/Sequential| **Parallel**                            |
| Stop if software detected                       | No                   | No                   | Yes (block start)    | **Yes (pause all transfers)**         |
| External CryptoSoft encryption                  | No                   | No                   | Yes                  | Yes                                    |
| Priority file management                        | No                   | No                   | No                   | **Yes (with queue handling)**          |
| Large file concurrency limitation               | No                   | No                   | No                   | **Yes**                                |
| Remote display interface                        | No                   | No                   | No                   | **Yes**                                |
| Single-instance application                     | No                   | No                   | No                   | **Yes**                                |
| Monitoring of network load                      | No                   | No                   | No                   | **Yes (auto reduce parallel jobs)**    |





# Activity Diagram: EasySave 3.0
![activity3](https://github.com/user-attachments/assets/c2c181df-e143-4ae4-a46e-647abd0eff10)

This diagram represents the full logic of EasySave version 3.0, integrating all new features while preserving existing flows from earlier versions.

---

## 🟢 Startup Flow

### 1. Launch WPF Application
- Starts the EasySave application with its graphical interface.

### 2. Check if Instance Already Running
- Prevents multiple instances from running simultaneously.
- If another instance is found, an error message is shown and the app exits.

### 3. Display Main Menu
- Menu options include:
  - Create Backup Job
  - Run One Backup
  - Run All Backups
  - Delete Backup Job
  - Settings
  - Exit

---

## ⚙️ Settings Flow

### 4. Configure Application Settings
- User can configure:
  - Language: English or French
  - Encryption file extensions
  - File size limit for large files
  - Priority file extensions
- Changes are applied and the user is returned to the main menu.

---

## 📁 Job Creation

### 5. Create a New Backup Job
- Input: Job name, source path, target path, backup type.
- Validation is performed.
- The job is added to the unlimited job list.

---

## 🔹 Run One Backup

### 6. Execute a Single Backup Job
- User selects a job to run.
- If not found: error is displayed.
- If found:
  - Blocked software is checked:
    - If detected → pause backup.
  - Otherwise:
    - For each file:
      - Check if it's a priority file.
        - If not, and priority files exist → wait.
      - Check file size:
        - If larger than limit and another large file is transferring → wait.
      - Begin file transfer.
      - If file matches encryption extensions:
        - Encrypt with CryptoSoft.
        - Measure and log encryption time.
      - Log the file transfer.
      - Update real-time progress.
      - Check if user triggered Pause/Stop:
        - Pause → wait until resumed.
        - Stop → abort current file and job.
    - After completion, update job status file.

---

## 🔁 Run All Backups

### 7. Start All Backup Jobs in Parallel
- If jobs exist:
  - All jobs are executed in parallel threads.
  - For each:
    - Network load is monitored:
      - If overloaded → reduce parallel jobs.
    - File processing includes:
      - Priority enforcement
      - Large file transfer rule
    - Log each action and update real-time progress.
    - Respect Pause/Stop signals per job.
- If no jobs available:
  - Message is shown.

---

## ❌ Delete Job

### 8. Remove a Backup Job
- User selects the job to delete.
- Job is removed and the updated list is shown.

---

## 🌐 Remote Console Support

### 9. Remote Monitoring and Control
- When a remote console connects:
  - Job list and progress are displayed.
  - Remote user can send Pause/Play/Stop commands.
  - Remote UI is updated in real time via sockets.

---

## 🔚 Exit Flow

### 10. Application Exit
- Exits the application cleanly when selected by the user.







# 🎯 Main Use Cases
![use drawio](https://github.com/user-attachments/assets/8aa25729-92ce-4ccb-ae51-71999193d0f0)

## 🔹 Create Backup Job
- Allows the user to define and add a backup job.
  - `«include» Full Backup`: Performs a full backup of all files.
  - `«include» Differential Backup`: Backs up only changed files since the last backup.

## 🔹 Run One Job
- Lets the user manually execute a selected backup job.

## 🔹 Run All Jobs
- Executes all defined backup jobs.
  - `«include» Execute Backup Jobs in Parallel`: Each job runs concurrently using threads.

## 🔹 Generate Log File
- Logs all backup activities.
  - `«include» Encryption Time Info`: Adds encryption time per file if applicable.

## 🔹 Use Graphical Interface (WPF)
- The user interacts through a WPF-based user interface.

---

# 🎯 New Advanced Features (v3.0)

## 🔹 Manage Settings
- Allows configuration of core system parameters.
  - `«include» Manage Priority Files`: User defines file types considered high-priority.
  - `«include» Enforce Large File Transfer Limit`: Prevents simultaneous large file transfers.
  - `«include» Reduce Parallel Jobs if Network Load High`: System throttles job execution dynamically.
  - `«include» Change Language`: User can switch UI language between English and French.

## 🔹 Control Jobs (Pause / Resume / Stop)
- Adds real-time control over backup execution.
  - `Pause Job`: Pauses current job after current file completes.
  - `Resume Job`: Resumes a paused job.
  - `Stop Job`: Immediately cancels the running job and its current task.

## 🔹 Remote Control
- Enables a remote workstation to:
  - Monitor all backup jobs
  - Send control commands (Pause/Play/Stop)

## 🔹 Temporarily Pause If Software Detected
- Pauses all transfers when specific blocked software is detected (e.g., Calculator).

## 🔹 Ensure Single Application Instance
- Prevents multiple instances of EasySave from launching on the same machine.









# SEQUENCE DIAGRAMS 
## 📊 Sequence Diagram 1: Execute Selected Backup Jobs
![1](https://github.com/user-attachments/assets/59c8a6a3-e91b-4e7a-a636-79b3bb741f59)

## 📝 Description

This sequence illustrates the workflow that occurs when a user initiates the execution of one or more selected backup jobs from the user interface.

### 🔹 Actors Involved
- **User**: Initiates the backup process.
- **UI**: Captures the user's action and forwards the command.
- **BackupJobsViewModel**: Determines which jobs to run and coordinates execution.
- **BackupJob**: Validates paths, executes the backup logic, and reports progress.

### 🔄 Flow Summary
1. The user clicks the **"Execute"** button in the UI.
2. The UI calls `ExecuteBackupJob()` on the `BackupJobsViewModel`.
3. The ViewModel determines the list of selected backup jobs.
4. For each selected job:
   - It validates the job paths.
   - Starts the backup process.
   - Sends progress updates including percentage, data size, and estimated time remaining.
5. After all selected jobs complete, the UI is updated with the execution status.

### ✅ Key Features Demonstrated
- Execution of multiple backup jobs.
- Validation of paths before execution.
- Real-time progress updates.
- Feedback loop from jobs back to the user interface.




# 📊 Sequence Diagram 2: Blocked Software Detection

![2](https://github.com/user-attachments/assets/71e0d62a-6358-4741-b4e4-8ef1fe741e2a)

## 📝 Description

This sequence details the behavior of the system when checking if any blocked software is running before starting a backup job.

### 🔹 Actors Involved
- **User**: Initiates a backup operation.
- **UI**: Sends the command to the ViewModel.
- **BackupJobsViewModel**: Coordinates the backup logic and safety checks.
- **SoftwareDetector**: Checks the system for any running applications that are flagged as "blocked".

### 🔄 Flow Summary
1. The user initiates a backup by clicking **"Execute"**.
2. The UI forwards this action to the `BackupJobsViewModel`.
3. Before starting any job, the ViewModel queries the `SoftwareDetector` to check for blocked software (e.g., Calculator).
4. If a blocked application is found:
   - The `SoftwareDetector` returns `true`.
   - The ViewModel halts execution and instructs the UI to show a warning message.
5. If no blocked software is detected:
   - The ViewModel proceeds with executing the backup job.

### ✅ Key Features Demonstrated
- Pre-execution safety validation.
- Real-time system state awareness.
- Conditional logic to prevent job execution under unsafe conditions.
- User feedback through the UI in case of blocked software.






# 📊 Sequence Diagram 3: Remote Control Commands (Pause / Resume / Stop)
![3](https://github.com/user-attachments/assets/19fbfa55-db83-42a9-bd95-61d366e1876c)

## 📝 Description

This sequence describes how remote commands (Pause, Resume, Stop) are handled by the system to control running backup jobs in real time.

### 🔹 Actors Involved
- **RemoteClient**: A remote user interface or monitoring tool.
- **RemoteClientService**: Sends user actions as socket messages.
- **RemoteServerService**: Receives messages from remote clients and processes them.
- **BackupJobsViewModel**: Applies the control command to the running backup jobs.

### 🔄 Flow Summary
1. The remote client sends a control command (e.g., `"pause"`, `"resume"`, or `"stop"`) to the `RemoteClientService`.
2. The command is forwarded via sockets to the `RemoteServerService`.
3. The server interprets the message and calls `HandleRemoteCommand()` on the `BackupJobsViewModel`.
4. The ViewModel performs the corresponding operation:
   - **Pause**: Sets a flag to pause the job after the current file transfer completes.
   - **Resume**: Resumes a previously paused job.
   - **Stop**: Immediately stops the current job and aborts any ongoing transfer.

### ✅ Key Features Demonstrated
- Full support for remote control of backup operations.
- Real-time response to external user commands.
- Thread-safe coordination of job control (Pause/Resume/Stop).
- Decoupled client-server communication using socket-based messaging.





# 📊 Sequence Diagram 4: Create Backup Job

![4](https://github.com/user-attachments/assets/a4b3de83-ef70-423f-805d-af3501c429d2)

## 📝 Description

This sequence illustrates the process followed when a user creates a new backup job through the UI.

### 🔹 Actors Involved
- **User**: Fills in the backup job details and submits the form.
- **UI**: Captures the input and triggers the creation process.
- **BackupJobsViewModel**: Manages job logic, validation, and coordination.
- **BackupManager**: Handles the internal job list and persists new jobs.

### 🔄 Flow Summary
1. The user fills out the backup job form (job name, source, target, type) and clicks **"Create"**.
2. The UI sends the job data to the `BackupJobsViewModel` via `CreateBackupJob()`.
3. The ViewModel validates the input using a `BackupJob` instance.
4. If the validation is successful:
   - The job is passed to the `BackupManager` to be stored or scheduled.
   - A success message is returned to the UI.
5. If the validation fails:
   - An error message is sent back to the UI to inform the user.

### ✅ Key Features Demonstrated
- Input validation before creating new jobs.
- Separation of concerns: ViewModel handles logic, Manager handles data.
- Immediate user feedback on success or failure.







# 📊 Sequence Diagram 5: Manage Priority Extensions

![5](https://github.com/user-attachments/assets/c543ad32-6c4d-4dee-bc3a-919a74bf0289)

## 📝 Description

This sequence shows how the user interacts with the settings UI to manage the list of file extensions considered high-priority during backup operations.

### 🔹 Actors Involved
- **User**: Adjusts the priority list by adding, removing, or reordering extensions.
- **SettingsView**: The UI where file extensions are configured.
- **BackupJobsViewModel**: Acts as the bridge between the UI and application configuration.
- **AppConfig**: Stores the priority file extension settings used during backup.






# 📊 Sequence Diagram 6: Language and Log Format Settings
![6](https://github.com/user-attachments/assets/f9347694-7ed4-478a-aa83-045b8349a524)

## 📝 Description

This sequence describes how the user changes the application's display language and log file format through the settings interface.

### 🔹 Actors Involved
- **User**: Selects a language or log format preference from the UI.
- **SettingsView**: The user interface for application preferences.
- **AppConfig**: Stores persistent application configuration such as language and log format.
- **Logger**: Component responsible for generating logs in the specified format.
- **WpfLanguageService**: Handles language switching across the WPF UI.

### 🔄 Flow Summary
1. The user selects a new **language** (e.g., `"fr"`) from the language settings.
2. `SettingsView`:
   - Updates the configuration in `AppConfig`.
   - Requests `WpfLanguageService` to apply the new language in the UI.
3. The user selects a new **log format** (e.g., `"xml"`).
4. `SettingsView`:
   - Updates the log format in `AppConfig`.
   - Instructs the `Logger` to use the newly selected format for future logs.

### ✅ Key Features Demonstrated
- Live switching of UI language via localization service.
- Configurable logging format (e.g., JSON, XML).
- Persistent storage of user preferences.
- Decoupled architecture for UI language and logging systems.


### 🔄 Flow Summary
1. The user performs one of the following actions in the settings:
   - **Add** a new file extension (e.g., `.zip`).
   - **Move** an existing extension up or down in priority.
   - **Remove** an extension (e.g., `.pdf`).
2. The `SettingsView` notifies the `BackupJobsViewModel` of the change.
3. The ViewModel updates the extension list in the `AppConfig`.
4. `AppConfig` saves the new priority ordering, which will be used during backup job execution.

### ✅ Key Features Demonstrated
- Real-time configurability of backup file priority.
- Centralized configuration management through `AppConfig`.
- Separation of UI interaction from underlying application settings.
- Reflects user-defined backup behavior with high flexibility.



# 📊 Sequence Diagram 7: File Transfer with Large File Control

![7](https://github.com/user-attachments/assets/f4db425a-f015-4ae5-828d-959e04888c56)

## 📝 Description

This sequence outlines how the system handles the execution of multiple backup jobs while respecting the constraint that no two large files are transferred at the same time.

### 🔹 Actors Involved
- **User**: Initiates the execution of all backup jobs.
- **UI**: Triggers the execution request.
- **BackupJobsViewModel**: Coordinates the launch of all jobs.
- **BackupJob**: Executes the file processing logic for each job.
- **Semaphore**: Controls access to large file transfers (to avoid simultaneous execution).
- **FileSystem**: Executes the actual file copy or encryption operation.

### 🔄 Flow Summary
1. The user clicks **"Execute All"** in the UI.
2. The UI calls `RunAllBackups()` on the `BackupJobsViewModel`.
3. For each job:
   - The job is executed, entering its file processing loop.
4. For each file in the job:
   - If the file size is **greater than or equal to the configured threshold**:
     - The job must **acquire a semaphore** to ensure no other large file is transferring.
     - The file is then copied or encrypted.
     - The semaphore is **released** after transfer completes.
   - If the file is **smaller than the threshold**:
     - It is processed immediately without semaphore restriction.

### ✅ Key Features Demonstrated
- Parallel execution of multiple jobs.
- Controlled access to resources when dealing with large files.
- Use of semaphores to enforce transfer rules and prevent bandwidth saturation.
- Efficient small file handling even when large file control is in place.




# 📦 Class Diagram: EasySave 3.0 Architecture Overview
![class](https://github.com/user-attachments/assets/59a10a62-021e-40f1-8366-dd7ed3d6e8da)

This class diagram represents the core structure and relationships between the major components in the EasySave v3.0 application, including models, view models, services, and the remote console subsystem.

---

## 🧱 Core Models

### `BackupJob`
Represents an individual backup task with logic for validation, encryption, and execution.

- **Key Attributes**: `Name`, `SourcePath`, `TargetPath`, `Type`, `LastBackupDate`
- **Key Methods**:
  - `Execute()`: Performs the backup operation.
  - `IsValid()`: Validates job paths and parameters.
  - `ShouldEncrypt()`: Determines if a file should be encrypted.
  - `LoadEncryptedExtensions()`: Loads extension rules.

### `BackupManager`
Manages the collection of all `BackupJob` instances.

- **Key Responsibilities**:
  - Adding and removing jobs.
  - Acting as the central job registry.

### `Logger`
Handles logging of file transfers and job statuses.

### `JsonHandler`
Loads and persists job configurations in JSON format.

### `CryptoService`
Performs file encryption and measures time taken for it.

### `AppConfig`
Stores global configuration values like priority files, thresholds, and language settings.

### `PriorityFileCoordinator`
Ensures priority files are processed first and manages coordination between jobs.

### `SoftwareDetector`
Detects if blocked software is running on the system to pause/resume jobs as needed.

### `NetworkMonitorService`
Monitors network usage to throttle parallel job execution when needed.

---

## 🖥 ViewModels & Commands

### `BackupJobsViewModel`
Main logic holder for backup-related actions.

- **Responsibilities**:
  - Creating, deleting, and executing jobs.
  - Managing state transitions (Pause, Resume, Stop).
  - Handling commands from the remote server.

### `SettingsViewModel`
Manages priority file configuration, network thresholds, and extension ordering.

### `RelayCommand`
Implements command logic used in MVVM for binding UI actions to logic.

### `LocalizationViewModel`
Handles translation of UI text based on the selected language.

### `AllBackupsProgressViewModel` & `BackupProgressViewModel`
Track real-time progress of each running backup job.

---

## 🪟 Views

- `BackupJobsView`, `SettingsView`, and `MainWindow` make up the WPF UI.
- `SettingsView` allows users to configure networking and priority rules.
- `MainWindow` connects the application structure and loads views.

---

## 🌐 Language Service

### `WpfLanguageService`
Manages localization and updates language dynamically at runtime.

---

## 🔌 Remote Server & Networking

### `RemoteServerService`
Receives remote commands and communicates with the main `BackupJobsViewModel`.

- Can start/stop the socket server and pass commands.

---

## 🖥 Remote Console Client

### `RemoteConsoleClient` (Package)

Includes the classes:
- `MainViewModel`: Manages remote commands and communication.
- `RemoteClientService`: Handles socket communication with the server.
- `MainWindow`: The remote WPF interface.

---

## 🔗 Key Relationships

- `BackupJob` depends on `Logger`, `CryptoService`, `PriorityFileCoordinator`, `SoftwareDetector`, and `AppConfig`.
- `BackupManager` maintains the list of `BackupJob`s.
- `BackupJobsViewModel` orchestrates interaction between jobs and services.
- `SettingsView` connects to the configuration and network monitoring layers.
- `RemoteServerService` communicates directly with `BackupJobsViewModel`.

---

## ✅ Key Architectural Highlights

- Separation of **core logic (models)** from **presentation (ViewModels + Views)**.
- Modular services for encryption, logging, configuration, and monitoring.
- Built-in support for **remote control**, **network sensitivity**, and **language switching**.
- MVVM-friendly design using `RelayCommand` and `ObservableCollection`.



# 🔮 EasySave v4.0 – Future Evolution Proposals

During the design of version 3.0, several strategic directions for future releases were identified. Below is a list of possible enhancements for version 4.0, with an analysis of their expected customer benefit versus required development time.

---

## 🧭 Feature Proposals

### 1. 🌍 Full Internationalization (i18n)
**Description**: Support additional languages beyond English and French (e.g., Spanish, German, Arabic, Mandarin).
- **Customer Benefit**: 🌟🌟🌟🌟
- **Development Time**: ⏳⏳
- **Notes**: Most of the WPF infrastructure is already in place. Needs translation files and possibly RTL support for some languages.

---

### 2. 📦 Cloud Storage Integration
**Description**: Allow backups to be stored in cloud services like Google Drive, Dropbox, or OneDrive.
- **Customer Benefit**: 🌟🌟🌟🌟🌟
- **Development Time**: ⏳⏳⏳⏳
- **Notes**: Requires API integrations and handling cloud auth (OAuth2). Adds great portability and redundancy.

---

### 3. 📈 Historical Analytics Dashboard
**Description**: View backup history, storage usage trends, success rates, job durations in a chart-based dashboard.
- **Customer Benefit**: 🌟🌟🌟
- **Development Time**: ⏳⏳
- **Notes**: Can use existing logs. Requires a UI component (charts) and aggregation logic.

---

### 4. 📲 Mobile Companion App (Optional)
**Description**: Allow users to receive push notifications and monitor job statuses from a mobile app (read-only).
- **Customer Benefit**: 🌟🌟🌟🌟
- **Development Time**: ⏳⏳⏳⏳⏳
- **Notes**: Involves API/server work + mobile frontend (Android/iOS). Highly engaging for advanced users or admins.

---

## 📊 Summary Table

| Feature                           | Customer Value | Dev Time | Notes                                     |
|----------------------------------|----------------|----------|-------------------------------------------|
| Full Language Support            | 🌟🌟🌟🌟         | ⏳⏳       | Uses existing infra, needs translations    |
| Cloud Backup (Drive, Dropbox)    | 🌟🌟🌟🌟🌟        | ⏳⏳⏳⏳    | OAuth + SDKs, adds huge value              |
| Backup Analytics Dashboard       | 🌟🌟🌟           | ⏳⏳       | Visualization of trends, uses log data     |
| Mobile Notification & Status App | 🌟🌟🌟🌟         | ⏳⏳⏳⏳⏳  | Push notifications + read-only monitoring  |

---

✅ We recommend starting with **Full Language Support** and the **Dashboard**, as they are fast to implement and offer broad user impact.
