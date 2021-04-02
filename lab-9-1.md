/var/www/html is the default web directory for Apache in CentOS
Create a php file that will use the "system" function for commands passed through GET parameters
This can be a simple 1-line script
<?php is the opening tag for php scripts. ?> is the closing tag.
$_GET is the built-in PHP variable for URL parameters passed through GET requests
e.g. if url was http://www.test.com/test.php?fname=cindy (Links to an external site.)   than $_GET['fname']   would be cindy
system() function - will run the system command within the ()
Use a browser to see if you can execute "cat /etc/passwd" through the php file.
Remember - you can't send "spaces" through a URL so need to use %encoding
Try other commands
Submit screenshot(s) of browser showing command execution
NOTE: Make sure that you are checking your log files:

/var/log/httpd/error.log

/var/log/httpd/access.log

III. PHP Ping Scanner

PHP Shells can also be used as a pivot point to internal networks.  

 Using the php script from II. - are you able to ping another IP in your VMWare environment?
Don't forget to limit the number of pings with something like the "-c3" switch
Use wireshark to see if pings are getting through
Don't forget your blank space %encoding
 post screenshot
Using the following snippet along with some GET parameters- you should also be able to create a lightweight scanner:
php-ping.png
HINT: make sure that you define the variable $ip - so you need a line above the exec function that sets the $ip variable based on what is sent in the "ip" parameter from the URL (using $_GET...)
post screenshot of successful "is alive"
IV. Build a PHP Web Shell with minimal "letters"

Scanning tools may look for php files with common functions like system() and exec().  It is possible to use GET and POST parameters to send the php functions as well as the system commands.

Create a web shell that only has the letters GET in the script:
HINTS:Collect both the php function (e.g. system) and the system command (e.g. /etc/passwd) as two different GET parameters
Use "&" to join multiple GET parameters                          (http://www.test.com/test.php?firstname=cindy&lastname=cyber
 Underscores (and double underscores, triple underscores...)can be used in (or as) variable names (e.g. $_=foo would be a variable called "_".
Post screenshot of your script and a successful cat /etc/passwd with this technique
V. User Web Shell to download files to the web server

Now that you are able to execute system command on the server - you can also download other files using curl, wget or other commands.  Attackers (and pen-testers) can use this to download additional scripts for pivot or local privilege escalation attacks - or a more feature-rich web shell.

Use curl to download a file from another server.
need to pass "-o /tmp/filename_you_want to  download the file
Remember the % encoding
If connected to Cyber VPN: test file that you can use to download: 192.168.4.243/sec335test.txt
If not on VPN (your server VM will need Internet access)- try and download todays regional weather forecast at http://www.weathergraphics.com/nws/sample/050830xx_nws_now.txt
Through your shell - you should also be able to issue a "ls /tmp" and see the file listed
Note: PHP and systemd links /tmp to /tmp/systemd-private....... if you want to look at the file on the local server
Post screenshot of  URL with the curl command as a parameter
VI. Obfuscating passed parameters to evade Intrusion Prevention Systems.  

Most IPS's will be looking for suspicious strings like /etc/passwd.  For that reason, many web shells employ obfuscation techniques to hide the intent of the parameters being passed or the php script itself.  

These techniques include:

base64_encode()   -  Encodes data with MIME base64 encoding
gzdeflate()   - Compresses a string using DEFLATE data format. gzinflate() decompresses it
str_rot13()  - Shifts every letter of a given string 13 places in the alphabet
So "/etc/passwd" becomes:

base64: L2V0Yy9wYXNzd2QK

rot13:  /rgp/cnffjq

gzip: ?O-I?/H,..O?