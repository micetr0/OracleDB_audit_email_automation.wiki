Welcome to the OracleDB_audit_email_automation wiki!

This is what the dir setup would look like on the server side

* Errorlogs / Log  - For logging (should probably combine)
* Process-Summary - Collection of all the ouputs - this is will all the outputs will be zipped to be mailed to admin for review
* PS Credential   - Securestrings used to drive the automation (should be using PowerShell SecretManagement module instead now that's available)

![image](https://user-images.githubusercontent.com/3849132/169644094-aa01b933-2a3a-4a21-93d1-5e1ce16b0aad.png)
