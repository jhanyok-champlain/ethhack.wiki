nmap using -sV to get the services we are using SMB for this lab.

`use auxiliary/scanner/smb/smb_version`\
`set RHOST`\
`run`

Once capturing the version we find an exploitable part of the target and exploit this was the exploit we used to get shell access through samba. 

![](https://github.com/jhanyok-champlain/ethhack/blob/main/lab%205-2%20pics.PNG)


