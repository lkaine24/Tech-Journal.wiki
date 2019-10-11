- In this lab we set up FS01 and connected it to our domain. We also set up a share that can only be accessed by the Sales group. Finally, we mapped a drive to this share.


1. First, I opened Group Policy Management
2. Next, I right clicked on Users and selected "Create a GPO in this domain, and Link it here...".
3. Next, I clicked the preferences dropdown under "User Configuration", and right clicked on "Drive Maps".
4. Next, I right clicked on "Drive Maps" and selected new mapped drive.
5. Next, I copied the path to the Sales directory into the "Location" field (\\FS-01-LUCAS\Sales), and assigned the letter "S" to it.
6. Finally, I pressed OK and rebooted the workstation.


