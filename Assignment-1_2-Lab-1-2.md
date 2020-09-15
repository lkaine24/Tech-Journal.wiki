**TheHarvester syntax:**
```
theHarvester -d <domain> -b <search engine>
```
Other useful flags include -f, which saves results into an HTML and XML file, -n, which performs a reverse query on all ranges discovered, -c, which performs a DNS brute force for the domain name, and -l, to limit the number of results to work with.

**metagoofil syntax:**
```
metagoofil -d <domain> -t <file type> -l <search limit> -n <download limit> -o <output directory>
```
**dnsrecon syntax:**
```
dnsrecon -d <domain> -a <no arguments>
```
The -a flag attempts a dns zone transfer

**netcraft usage:**

To use netcraft first click on this link: https://sitereport.netcraft.com

Then enter a URL for Netcraft to look up.

Netcraft will then print out a multitude of information about the website including the technology being used.

**Google Hacking:**

intitle:

inurl:

intext:

filetype:

site:

inanchor:

**Troubleshooting:**

I could not get theHarvester to produce a results.html file. To get further information I instead utilized exiftool. This tool extracts and displays metadata about files and can provide information such as who created the file, when it was created, and other valuable information.