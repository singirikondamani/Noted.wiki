## To perform the LDAP enumeration on target network and find out number users associated with domain 
## Use the Tools : idapsearch 
1. Step: ldapsearch tool is default installed on the parrot OS 
1. Step: To identify the base Run→ Sudo su  →  ldapsearch -h
1. **Get All Information from the Directory:** (Version also available in same output) → `ldapsearch -x -h 0.0.0.0 -b "DC=CEHORG,DC=COM" "(objectClass=*)"`
1. **List the users:** `ldapsearch etc/openldap/ldap.config`
1. **Get the list of users:**  → `run ldapsearch -h → ldapsearch -x -h 0.0.0.0 -b "DC=CEHORG,D=COM" "objectclass=Users" `
1. **Get Details of a Specific User:** → `ldapsearch -x -h 0.0.0.0 -b "DC=CEHORG,DC=COM" "(sAMAccountName=johndoe)"`
1. **Retrieve Specific Attributes for a User:** →  `ldapsearch -x -h 0.0.0.0 -b "DC=CEHORG,DC=COM" "(sAMAccountName=johndoe)" cn mail memberOf`
1. **Retrieve Administrative Accounts:**→ `ldapsearch -x -h <ldap_server> -b "DC=CEHORG,DC=COM" "(memberOf=CN=Domain Admins,CN=Users,DC=CEHORG,DC=COM)"`
1. **List All Users and Their Password Attributes:** → `ldapsearch -x -h <ldap_server> -b "DC=CEHORG,DC=COM" "(objectClass=user)" sAMAccountName userPassword`
1. **Retrieve User Passwords (If Available)**→ `ldapsearch -x -h <ldap_server> -b "DC=CEHORG,DC=COM" "(sAMAccountName=johndoe)" userPassword`

## To perform the SMB enumeration on target network
----
## To perform the FTP enumeration on target network
----
## To perform the SNMP enumeration on target network
----
