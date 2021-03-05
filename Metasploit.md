## Metasploit
Here is the documentation https://www.kali.org/docs/tools/starting-metasploit-framework-in-kali/\
Here are the first few commands to start it on a Kali Box\
`sudo service postgresql start`\
`ss -ant` This verifies that it is listening on port 5432\
`sudo msfdb init` Initiates the creation of necessary directories/databases/configurations\
`msfconsole` Start Metasploit Console\

https://www.sans.org/security-resources/sec560/misc_tools_sheet_v1.pdf\\
Below are useful WORKSPACE commands\
`workspace -a <name>` Create a workspace\
`workspace <name>` Switch to workspace\
`workspace Shows` current workspace\

This is an db_nmap scan\
`db_nmap <ip-address>`\

To begin searching and using exploits\
`search <service/version> \` search for an exploit for whatever service\
`use <path/to/exploit>` to assign the exploit using its path\
`info` shows you the information about the exploit\
`show options` shows you the optional and non-optional but necessary configurations\
`set <option> <value>` to set an option (eg. RHOSTS 192.168.10.47)\
`unset <option> <value>` to unset an option\
`exploit` or `run`\

This shows information which has been acquired within the workspace\
`hosts` shows the host scanned\
`services` shows all services discovered\
`creds` shows any credentials discovered