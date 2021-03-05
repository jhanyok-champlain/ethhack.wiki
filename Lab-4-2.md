### Cewl
Grabs all words and email addresses from the website\
`cewl -e(if u want emails too) -v <url> -w <writeout-file>`\

### Rsmangler
Using a wordlist created already with cewl, mangle it using this general command
`rsmangler --file <list> --output <mangledlist> --min 9 --max 12`

### Hydra
General SSH brute force syntax\
`hydra -l <username> -P <passwords.txt> <ipaddress> ssh`\

### Medusa
General http webserver bruteforce\
`medusa -h <ipaddress> -u <username> -P <passwords.txt> -M http`