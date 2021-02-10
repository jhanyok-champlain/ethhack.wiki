Again nothing crazy technical here - the submission has all the details. 

## Submission
https://docs.google.com/document/d/1ELs2QjIgqYk39w0fjLkGuSnd9g2GVr40ICajnn26Z3M/edit
Assignment 1-2
Jonathan Hanyok
I'll be investigating Robinhood Securities LLC. “Robinhood.com”

Their website is Robinhood.com with an IP address of 34.206.105.153. They use AWS for their  hosting service and have multiple web servers, a net,com,org and a uk variant. The domain was registered in 1995 but has transferred hands since. 

Robinhood Securities is an online only brokerage company that makes money through premium membership to their trading platform and from gains on uninvested cash. 

2.



3.
I used “dnsrecon -d robinhood.com -a” This tries to perform zone transfers against the following dns servers. All transfers failed.

This shows robinhood is most likely hosted on AWS
The following were the mail servers found. 

4. I looked up webull.com its another brokerage website that only functions online. 
They also use aws and the website is hosted on and EC2 instance (same as robinhood) It is cloud computing. 

5.
I wont screenshot all the exiftool pdf files but here is the directory and the one I found most interesting. Not a lot of info to help with further recon. 


6.
Ceo: Wes Moore
Cio: Bill Cromie
Sysadmin: Antonio Matos
HR head:  Davey Nickels

