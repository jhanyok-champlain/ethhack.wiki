Some useful nmap commands below:
`nmap -sO` Good scan \
`nmap -sS` Simple Scan - the default scan for nmap, it only sends SYN packets.\
`nmap -sT` TCP connect - similar to a default TCP SYN but it completes 3 way handshake.\
`nmap -sF` FIN scan - sends packets to each port using only the FIN flag\
`nmap -iL input file` - allows you to input from a list of hosts/networks\
`nmap -sV service v.x` - option will probe open ports to determine the service and its version\
`nmap -p specify port` -specify ports/port ranges.\
`nmap -O` OS detection - enables OS detection