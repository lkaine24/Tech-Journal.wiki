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
