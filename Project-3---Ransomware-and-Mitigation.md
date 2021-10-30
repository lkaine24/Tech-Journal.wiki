## 1.) Install and configure Wazuh Server

### 1a.) Run the following command:

`curl -so ~/unattended-installation.sh https://packages.wazuh.com/resources/4.2/open-distro/unattended-installation/unattended-installation.sh && bash ~/unattended-installation.sh`

If your machine does not have the minimum required specifications, the installation will fail.

Make note of the passwords for each user at the end!

### 1b.) Next, allow ports 1514 and 1515 tcp through the firewall with firewall-cmd

![image](https://user-images.githubusercontent.com/54637271/135171063-9254b4ac-419b-459c-9eaf-fd9fa8897732.png)

### 1c.) Create a VirusTotal Account and gather your API key

![image](https://user-images.githubusercontent.com/54637271/135171844-7897c4f4-303c-4072-b9a4-d628d89d4816.png)

### 1d.) Add the following to /var/ossec/etc/ossec.conf on the manager under "ossec_config" and replace the blue line with your API key

![image](https://user-images.githubusercontent.com/54637271/135172037-638a08d3-675e-4896-a537-6703df0ccab8.png)

### 1e.) Add the following rules to /var/ossec/etc/rules/local_rules.xml. Here we are monitoring /root on the manager and C:\test on the Windows agent.

![image](https://user-images.githubusercontent.com/54637271/135172411-f1249bd0-dd83-4aa4-a5f9-1336870fbcb7.png)

Add the following rules to /var/ossec/etc/rules/local_rules.xml

![image](https://user-images.githubusercontent.com/54637271/135174972-29cb574a-9cf3-4799-bc8b-546f94d87d9e.png)

### 1f.) Add active response command and configuration in ossec.conf:

![image](https://user-images.githubusercontent.com/54637271/135172906-1817ac94-3fd2-4135-9ae0-079050258e82.png)

![image](https://user-images.githubusercontent.com/54637271/135173038-6102860d-6eb4-4921-8bd1-8851b91ba9e2.png)

### 1g.) Make the following addition to syscheck in /var/ossec/etc/ossec.conf

![image](https://user-images.githubusercontent.com/54637271/135173963-911238a0-a1b9-4497-9bac-a483a092d115.png)

### 1h.) Add the following script to /var/ossec/active-response/bin/remove-threat.sh. Credit: [Wazuh Documentation](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/ar-use-cases/removing-malware.html)

```
#!/bin/bash

LOCAL=`dirname $0`;
cd $LOCAL
cd ../

PWD=`pwd`

read INPUT_JSON
FILENAME=$(echo $INPUT_JSON | jq -r .parameters.alert.data.virustotal.source.file)
COMMAND=$(echo $INPUT_JSON | jq -r .command)
LOG_FILE="${PWD}/../logs/active-responses.log"

#------------------------ Analyze command -------------------------#
if [ ${COMMAND} = "add" ]
then
 # Send control message to execd
 printf '{"version":1,"origin":{"name":"remove-threat","module":"active-response"},"command":"check_keys", "parameters":{"keys":[]}}\n'

 read RESPONSE
 COMMAND2=$(echo $RESPONSE | jq -r .command)
 if [ ${COMMAND2} != "continue" ]
 then
   echo "`date '+%Y/%m/%d %H:%M:%S'` $0: $INPUT_JSON Remove threat active response aborted" >> ${LOG_FILE}
   exit 0;
 fi
fi

# Removing file
rm -f $FILENAME
if [ $? -eq 0 ]; then
 echo "`date '+%Y/%m/%d %H:%M:%S'` $0: $INPUT_JSON Successfully removed threat" >> ${LOG_FILE}
else
 echo "`date '+%Y/%m/%d %H:%M:%S'` $0: $INPUT_JSON Error removing threat" >> ${LOG_FILE}
fi

exit 0;
```

1i.) Install jq and change script permissions

`sudo yum install jq`

`chmod 750 /var/ossec/active-response/bin/remove-threat.sh`

`chown root:ossec /var/ossec/active-response/bin/remove-threat.sh`

1j.) Finally, restart the wazuh manager

`sudo systemctl restart wazuh-manager`


## 2.) Install and configure Wazuh Agent on Windows 10

### 2a.) Download the installer [here](https://packages.wazuh.com/4.x/windows/wazuh-agent-4.2.2-1.msi)

Follow the installation steps

### 2b.) Navigate to C:\Program Files (x86)\ossec-agent\ and run the command:

`.\agent-auth.exe -m <manager_IP>`

### 2c.) Edit ossec.conf in the ossec-agent directory to include your Wazuh Manager's IP address like the following example:

![image](https://user-images.githubusercontent.com/54637271/135170571-0a021634-c7d7-47da-af6a-6cddf9a64698.png)

Add the following configuration under syscheck in ossec.conf on the windows agent:

![image](https://user-images.githubusercontent.com/54637271/135174633-2e192dc7-e731-497c-99c1-b0b9b67166e5.png)

### 2d.) On Windows CMD restart the agent with the following commands:

`net stop wazuh`

`net start wazuh`

## 3.) Install Areca Backup on Windows 10 Agent

### 3a.) Install requirements

Go to the [Downloads Page](https://sourceforge.net/projects/areca/files/areca-stable/) and download the latest stable exe for 64 bit windows.

Install latest version of Java [here](https://java.com/en/download/)

Launch the executable and follow the installation instructions

### 3b.) Click on Edit -> New Target

In Main, choose a local repository. If you don't know what to put here, choose an internal hard drive that you want to back up like C:\

In Sources, choose the files and directories that you would like to back up in the hard drive that you chose in Main

Lastly, if you would like you could add a description in the Description section.

### 3c.) Perform a backup
Right-click on your newly created target on the left hand side and choose "backup."

Choose an incremental, differential, or full backup. Then click "Start backup."

To recover a backup, click on "Logical View" in the middle of the screen. Then right-click and choose "Recover."

Choose your desired options and click "OK."