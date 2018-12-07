### Boxstarter
* [boxstarter](https://boxstarter.org/)

### Chocolatey
* [chocolatey install](https://chocolatey.org/install)

Run as Admin in PowerShell:
```
> Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

### Install WSL
* [WSL install](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

Run as Admin in PowerShell:

```
> Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
... restart computer ...
> choco install -y Microsoft-Windows-Subsystem-Linux -source windowsfeatures
> Invoke-WebRequest -Uri https://aka.ms/wsl-ubuntu-1804 -OutFile ~/Ubuntu.appx -UseBasicParsing
> Add-AppxPackage -Path ~/Ubuntu.appx
```

### WSL - Windows Subsystem for Linux
* [Windows Subsystem for Linux Documentation](https://docs.microsoft.com/en-us/windows/wsl/about)
* [Windows Subsystem for Linux Blog](https://blogs.msdn.microsoft.com/wsl/)
* [Install WSL with Chocaley](https://youtu.be/6brrLutInCw?t=3238)



### Hyper-V on Windows 10
* [Hyper-V on Windows 10](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/)
* [Virtualization Blog](https://blogs.technet.microsoft.com/virtualization/)