# Windows Admin Center

### Install WAC on Windows Server Core

- Download the msi installer

`Invoke-WebRequest 'https://aka.ms/WACDownload' -OutFile "$pwd\WAC.msi"`

- Add firewall rules

`New-NetFirewallRule -DisplayName "Allow Windows Admin Center" -Direction Outbound -profile Domain -LocalPort 6516 -Protocol TCP -Action Allow`

`New-NetFirewallRule -DisplayName "Allow Windows Admin Center" -Direction Inbound -profile Domain -LocalPort 6516 -Protocol TCP -Action Allow`

- Access web application

Navigate to https://<WAC_IP>:6516

### Adding extensions to WAC

While logged into WAC, go to settings in the top right, and select the box on the left named "extensions"

Install the Active Directory and DNS extensions

Connect to your domain controller via WAC with a domain admin account

The "Active Directory" and "DNS" extensions should appear under the "tools" section on the left hand side.

### Enabling remote powershell

On the machine that you wish to gain a remote powershell window, open powershell as an administrator and execute the following command:

`Enable-PSRemoting -Force`

- Add a firewall rule to allow the WinRM service through the firewall

Click start and search for "firewall"

Click on it and then click on "Advanced settings"

Right click on "Inbound Rules" and create a new rule. On the "Rule Type" step, under Predefined choose "Windows Remote Management." Select next and make sure that the action is "allow"

### Enable RDP

Go to Control Panel -> System and Security - System

Click on the Remote tab

In the Remote Desktop section, check the box for "Allow remote connections to this computer"

### WAC Implications

WAC is much more convenient than traditional remote administration, as you have all of your machines in one consolidated area to manage. You can quickly bounce between managing machines via the Powershell tool provided in WAC. There are also many other tools that make administration much faster and simpler. However, this doesn't mean that the service is more secure. All a user needs is one set of credentials to access WAC, and then they can view and manage every machine that you have connected to the service if the admin has checked the "use these credentials to connect to every machine" option. While the service is more convenient, it is not more secure.
