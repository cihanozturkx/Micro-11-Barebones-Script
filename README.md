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
- Windows 11 ISO
- Stock Windows 11
- PowerShell 7.7

## 📝 Notes
- Tested on Windows 11 Home 26H2: The ISO file is 1.07 GB and the total installation size came around 3.80 GB
- Always test it on VM first
- No GUI or selections other than choosing image and edition
- StartAllBack versions are not shared on GitHub
- WinRE, Windows Defender, Windows Updates are removed. No support for recovery, updates and servicing
- You can try running script on debloated Windows. But you will face DISM errors since DISM relies on WinSxS. A stock Windows is recommended
- Will occasionally prepare an ADK version of the script to resolve the DISM issues so you can use it on debloated Windows too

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

