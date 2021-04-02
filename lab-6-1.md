$ var_function=‘() { echo ‘shellshock-example’;}'
$ echo $var_function
() { echo shellshock-example;}    Displays variable as string
 

NOTE: spaces after () and {    - It will not work if missing spaces
2. See what happens when you than pass that function to a child shell:

e.g. 
$ var_function=‘() { echo ‘shellshock-example’;}'
$ echo $var_function
() { echo shellshock-example;}    Displays variable as string
$ export var_function 
$ bash
bash-3.2$ var_function
shellshock-example    Displays the results of the echo command
3.  Now- try and terminate the function and see if it can execute an arbitrary command

Single quotes for the whole function, including arbitrary code    
add a ;  after the } and then follow it with an echo command.



4. Take a screenshot showing that the arbitrary code executes when you start a new shell (bash)

 

II. Set up Apache CGI on Target 1

Create a ScriptAlias directive to link /usr/lib/cgi-bin to /cgi-bin

1. Edit /etc/apache2/apache2.conf and add (use sudo. Can add to end of file):

ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
<Directory "/usr/lib/cgi-bin">
Options +ExecCGI
AddHandler cgi-script .cgi
Options FollowSymLinks
</Directory>
 

2. Create a sec335.cgi file in /usr/lib/cgi-bin (use sudo)

#!/bin/bash
echo "Content-type: text/plain" 
echo 

echo "The Time is:"
date