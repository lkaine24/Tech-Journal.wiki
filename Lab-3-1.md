**Command format**

`sudo nmap --script <category> <target>`

**Useful Categories for Vulnerability Stage of Pentest**

Vuln - Checks for known vulnerabilities

Auth - Looks for credentials on the system but does not brute force

Malware - Checks for malware and backdoors

**Troubleshooting**

I was not finding any information on target2 for a good amount of time. Eventually I realized that I never started any services on it. Once I started services such as X11, httpd, and mysql I was able to find a lot more information using category scripts.