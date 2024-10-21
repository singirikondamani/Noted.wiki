# Gathering the information of the website any information like geolocation, DNS any etc. 
## Use the Tool : BillCpiher 
### Commands: 
1. Step: `Sudo su` → `cd BillCipher`  → `run Python3 billcipher.py` 
2. Step: Select the option from the list according to task.
3. Step: Enter the target website and IP address (get the IP of the target domain).
4. Step: Enter to run the tool and get the output and analysis and get the answer.

![image](https://github.com/user-attachments/assets/ec338da8-41a4-4aaa-a3f3-8f25f01412c7)

# To check any domain or IP DNS zone transfer enabled or disabled use the below method 
## Use the Tools : DIG, BillCipher,DNSEnum,DNSRecon
### Method-1:
1.  Step: `Sudo su` → `cd BillCipher`  → `run Python3 billcipher.py `
2.  Step: Select the option from the list according to task.
3.  Step: Enter the target website and IP address (get the IP of the target domain).
4.  Step: Enter to run the tool and get the output and analysis and get the answer.
### Method-2:
1. Step: dig the domain name name server  → `dig ns <domain name>`
1. Step: after obtained the name server for from above command run zone transfer and  check  → `dig axfr @name.server/ip <domain name>`
1. Step: Analyze the answer if the output shows the fail to zone transfer answer  accordinging.
1. To Identify the name server Using the dig tool →  `dig ns <domain name>`
### Method-4:
`Sudo su` → `cd dnsrecon` →` run Python3 dnsrecon.py  -h [www.domain.com](http://www.domain.com/)`
![image](https://github.com/user-attachments/assets/64650276-8880-43b0-b177-6975a05ebab5)
### Method-5:
DNSenum is default tool installed in kali or parrot run the → `dnsenum --enum www.domain.com`

















