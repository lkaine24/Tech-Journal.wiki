### Creating OAuth App on Github

Go to settings -> developer settings -> oauth apps

Click on "New OAuth App"

Give the app a name, and logo if you wish

If you want to access the application from anywhere on the internet, you must change the homepage URL and authorization callback URL from 127.0.0.1 to the public IP/hostname of the host hosting your flask application.

Generate a client secret and copy the string somewhere. It will go in a configuration file.

### Create the actual application in python

Use the [following](https://github.com/lkaine24/Tech-Journal/blob/master/docs/SEC440/oauth-lab/source/app.py) as an example

Create a creds.json file that holds the client id, client secret, authorization base url, and token URL

### Reflection

This lab wasn't too bad, and I did not run into too many issues. One that I did run into included a weird issue with json. I was getting an error saying that there was no attribute "loads" for strings. So to fix this I installed the "simplejson" module for python and imported json from that. The second issue I ran into was related to when I ported my application to the cloud. At first, it was redirecting me to 127.0.0.1 after granting my account access to the app. I quickly realized that I never changed my homepage and callback URL's in my github oauth app. After changing these my problem was solved.

### Install dependencies and create python virtual environment for your app

`sudo apt update`

`sudo apt install -y build-essential python3-pip libffi-dev python3-dev python3-setuptools libssl-dev`

`sudo apt install python3.8-venv`

mkdir 'folder_name'

cd to the folder

`python3 -m venv venv`

`source venv/bin/activate`

`pip3 install wheel`

### Create requirements.txt

```
requests==2.21.0
Flask==1.0.2
oauthlib==3.0.1
requests_oauthlib
pyOpenSSL==19.0.0
Flask-Login==0.4.1
```

Install with `pip3 install -r requirements.txt`

Run the app with `python3 app.py` 