** To start Nessus **

`sudo systemctl start nessus`

** Creating Policies **

Click on Policies tab on the left side of the screen

Next click on "New Policy" in the top right hand side of the screen

Click "Advanced Scan" to create your own scan

Unless you want to scan the host the Nessus server is on, go to Discovery-> Host Discovery and uncheck "Test the local Nessus Host"

If you have credentials to access the target host, go to the credentials tab and enter them there

If you don't, then go to the plugins tab and disable every "Local Security Check". These will only work if you have credentials for the target host

** Creating Scans **

Click on My Scans tab on the left side of the screen

Click on "New Scan" on the top right hand side of the screen

Click on User Defined

Choose desired policy

Enter target(s)

Click Save