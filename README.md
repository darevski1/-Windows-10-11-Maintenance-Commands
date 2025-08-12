# Windows 10/11 Maintenance Commands

This repository contains a comprehensive list of useful commands and tools for maintaining Windows 10 and Windows 11 systems, provided in an easy-to-use Excel format.

## About

The Excel file organizes essential Windows maintenance tasks by category, describing commands and their usage. This resource is designed for IT professionals, system administrators, and advanced users who want to quickly find and execute important Windows commands for troubleshooting, optimization, and recovery.

## Features

- Commands categorized by task type (System File, Disk, Network, Power, Security, Boot, etc.)
- Clear descriptions for each command
- Ready to copy-paste into Command Prompt or PowerShell
- Covers tasks such as system file repair, disk checking, network resetting, power management, Windows update troubleshooting, and more

## How to Use

1. Open the Excel file (`Windows_10_11_Maintenance_Commands.xlsx`) using Microsoft Excel or a compatible spreadsheet program.
2. Browse or search for the command based on your current maintenance task.
3. Copy the command and run it in an elevated Command Prompt or PowerShell window.
4. Some commands require administrator privileges; right-click Command Prompt or PowerShell and choose **Run as administrator**.

## Sample Commands Included

| Category       | Task                           | Command / Tool                         | Description                                  |
|----------------|--------------------------------|--------------------------------------|----------------------------------------------|
| System File    | Check System File Integrity     | `sfc /scannow`                       | Scans and repairs corrupted Windows files    |
| Disk           | Check Disk for Errors           | `chkdsk C: /f /r`                    | Checks and repairs disk errors on drive C:   |
| Network        | Flush DNS Cache                | `ipconfig /flushdns`                 | Clears DNS resolver cache                      |
| Power          | Generate Power Efficiency Report| `powercfg /energy`                   | Creates a detailed power usage report         |
| Recovery       | Open System Restore            | `rstrui`                            | Launches the System Restore wizard            |
| Boot           | Repair Bootloader              | `bootrec /fixmbr`                    | Fixes the Master Boot Record                   |

## Important Notes

- Always run commands with caution, especially those modifying system or boot configurations.
- Ensure you have recent backups before performing major system repairs.
- Running some commands requires administrator privileges.
- Not all commands are suitable for every situation; understand their function before use.

## Contributing

Contributions are welcome! Please open issues or pull requests to suggest new commands, improvements, or corrections.

## License

This project is licensed under the MIT License.

---

*Created by [Your Name]*  
*Date: 2025-08-12*
