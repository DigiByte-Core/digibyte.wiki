# Windows DigiByte Core Wallet Troubleshooting Guide

This guide is designed to help you diagnose and resolve crashes with the DigiByte Core Wallet on Windows. It covers how to check Windows Event Viewer logs, review wallet-specific debug logs, monitor system resources, and consider other common causes like antivirus interference or permission issues.

---

## 1. Check Windows Event Viewer Logs

### Open Event Viewer:
- Press **Windows + R**.
- Type `eventvwr.msc` and press **Enter**.

### Navigate to Application Logs:
- In the left pane, expand **Windows Logs** and select **Application**.
- Look for **Error** or **Critical** entries around the time of the crash.
- Double-click an entry to view details such as:
  - **Faulting Application Name:** Might be listed as `digibyte-qt.exe` or similar.
  - **Fault Module Name:** Indicates the module or DLL that caused the crash.
  - **Exception Code:** Use this for further troubleshooting research.

---

## 2. Review DigiByte Core Wallet Logs

### Locate the Debug Log:
- Navigate to the wallet’s data directory, typically at:  
  `%APPDATA%\Digibyte\`
- Open the `debug.log` file with a text editor.

### What to Look For:
- **Error Messages & Warnings:** Identify any recurring issues or specific error messages.
- **Data Corruption:** Look for indications of corrupted blocks or database errors.
- **Network Issues:** Check for connectivity errors with DigiByte nodes.
- **Configuration Issues:** Errors that might be related to misconfigurations in the `digibyte.conf` file.

---

## 3. Additional Troubleshooting Steps

### Antivirus and Security Software:
- **Interference:** Antivirus programs might incorrectly flag wallet components.
  - Temporarily disable the antivirus to see if the crash persists.
  - Add the Digibyte Core Wallet to the antivirus exclusion list if necessary.

### Running as Administrator:
- Right-click the DigiByte Core Wallet shortcut.
- Select **Run as administrator** to ensure the app has the necessary permissions to access files and network resources.

### Compatibility and Updates:
- **Compatibility Mode:**  
  - Right-click the wallet executable.
  - Go to **Properties > Compatibility** and try running in compatibility mode for an earlier Windows version.
- **Software Updates:**
  - Confirm you are using the latest version of the DigiByte Core Wallet.
  - Ensure your Windows system and drivers are up-to-date.

---

## 4. Monitor System Resources with Task Manager

### Checking Memory Usage:
- **Open Task Manager:**
  - Press **Ctrl + Shift + Esc** or right-click the taskbar and select **Task Manager**.
- **Review Memory Allocation:**
  - Click the **Performance** tab and select **Memory** to view current usage.
  - Ensure that your system has at least **12 GB of available RAM** for the DigiByte Core Wallet to run smoothly.
- **If Memory is Low:**
  - Close unnecessary applications to free up memory.
  - Consider upgrading your system's RAM if you consistently run low on available memory.

---

## 5. Advanced: Reindexing and Resyncing

- If the debug log suggests blockchain data corruption:
  - Run the wallet with the `-reindex` command line option to rebuild the blockchain index.
  - Consider backing up your wallet and performing a fresh blockchain download if issues persist.

---

Follow these steps to pinpoint the cause of crashes and take the necessary corrective actions. This guide is intended to be a quick reference for anyone troubleshooting issues with the DigiByte Core Wallet on Windows.


See if you can find more information with the above guide and if you do please paste info here and let us know.
