**CEWL syntax**

`cewl -w <output file> <URL>`

**RSMANGLER syntax**

`rsmangler -m <minimum characters> -x <maximum characters> --file <input file> --output <output file>`

**Useful RSMANGLER params**

All options are on by default, specifying these params turn them off

--na: add 1 - 123 to the end of the word

--nb: add 1 - 123 to the beginning of the word

--capital, -c: capitalise the word

--upper, -u: uppercase the word

--lower, -l: lowercase the word

--double, -d: double each word

--reverse, -r: reverser the word

**Medusa Syntax/notes**

`sudo medusa -h <target ip> -u <username> -P <password file> -M <module>`

Medusa works great for HTTP brute forces, but I found it to be very slow when attempting SSH brute force attacks.

Useful flags:

-H <file containing target hostnames or IP addresses>

-U <File containing usernames>

-O <file to append logs to>

-m <parameter to pass to module>

-t <total number of logins to be tested concurrently>

-T <Total number of hosts to be tested concurrently>

**Hydra Syntax/notes**
sudo medusa -h 192.168.4.246 -u dpaden -P mangled.devin -M http
rsmangler -m 9 -x 12 --file devin.wl --output mangled.devin