### Creating OAuth App on Github

Go to settings -> developer settings -> oauth apps

Click on "New OAuth App"

Give the app a name, and logo if you wish

If you want to access the application from anywhere on the internet, you must change the homepage URL and authorization callback URL from 127.0.0.1 to the public IP/hostname of the host hosting your flask application.

Generate a client secret and copy the string somewhere. It will go in a configuration file.

### Create the actual application in python

Use the [following](https://github.com/lkaine24/Tech-Journal/blob/master/docs/SEC440/oauth-lab/source/app.py) as an example