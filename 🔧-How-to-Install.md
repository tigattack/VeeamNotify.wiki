# Requirements:
* Veeam Backup & Replication 11 or higher.
* PowerShell 5.1 or higher.

# Install Methods

* Option 1: Use a simple one-line install script to download and execute the installer, then simply run follow the prompts.
* Option 2: Download and run the install script manually.
* Option 3: Install manually.

Note: Options 1 and 2 will also optionally configure any supported Veeam jobs to work with VeeamNotify.

## Option 1

📝 NOTE: Please inspect [Installer.ps1](/tigattack/VeeamNotify/blob/main/Installer.ps1) prior to running to ensure safety. I already know it's safe, but you should verify the security and contents of any script from the internet you are not familiar with.

1. Launch PowerShell as Administrator on your Veeam server.
2. Run the following command:
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/tigattack/VeeamNotify/main/Installer.ps1'))
```

## Option 2
1. Download [Installer.ps1](/tigattack/VeeamNotify/blob/main/Installer.ps1).
2. Open PowerShell (as Administrator) on your Veeam server.
3. Run the following commands:
```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process -Force
Unblock-File C:\path\to\Installer.ps1
C:\path\to\Installer.ps1
```

[//]: # (The image below is commented out as it's very out of date)
[//]: # (<img src="https://github.com/tigattack/VeeamDiscordNotifications/blob/dev/asset/installer.png?raw=true" alt="Installer Example" width="75%"/>)

## Option 3

~~Follow the [setup instructions](https://blog.tiga.tech/veeam-b-r-notifications-in-discord/).~~

At time of writing, the manual setup instructions are out of date. Large parts of it are still valid, but some adaptions will be necessary if you wish to follow it.

I will update it ASAP.