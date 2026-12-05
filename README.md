Statement from developer 📢
> I was publishing the customized version of Windows on different forums and communities since 2011, but as I got older, I thought of sharing my knowledge with everyone through this PowerShell script.

This PowerShell script was written by "mackyreddy", the maker of Windows Micro 11 Barebone ISOs, and is shared here with his consent. All credits goes to him. I will not change the code, but only publish new version if developer shares it. So feel free to fork and contribute!

## 🛠️ Features
- **Basically everything is removed beside basic desktop functionality**
- Fully automated in PowerShell
- Deep component (CBS aware) clean-up
- WinSxS clean-up
- Driver clean-up
- Boot image clean-up
- Registry clean-up
- Registry tweaks
- Prepares a compressed ISO in ESD format
- Supports both x64 and ARM64 ISOs

## 💻 Requirements
- Stock Windows 11
- PowerShell 7.7
- Windows 11 24H2+ ISO

## ❌ Not Supported
- Windows 10 ISOs
- Windows Defender
- Windows Updates
- Windows Recovery
- Servicing
- Live Editing

## 📍 Usage
- Place the folder containing the script onto the C: drive
- Mount the ISO
- Launch the script using the command in the text file
- Choose drive and edition
- All steps are fully automated after that, generated ISO will be on your script folder

## 🔀 Workflow
<details>
  <summary>Click to expand</summary>

- Folder Ownership Acquisition
- System Package Removal
- Aggressive Manual File Cleanup
- WinSxS Reduction
- Registry Tweaks and Configuration
- Windows Services Optimization
- Custom File and Application Injection
- Install.wim Registry Cleanup
- Boot.wim Manual File Cleanup
- Boot.wim Registry Cleanup
- WIM-to-ESD Conversion
- ISO Directory Cleanup
- ISO Creation
- Temporary File Cleanup
- Done
</details>

