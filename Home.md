This is what the dir setup would look like on the server side thats running the automation

* Errorlogs / Log  - For logging (should probably combine)
* Process-Summary - Collection of all the ouputs - this is will all the outputs will be zipped to be mailed to admin for review
* PS Credential   - Securestrings used to drive the automation (should be using PowerShell SecretManagement module instead now that's available)

Pre-req (on automation server):

* 7Zip installed 

Database setup:

* Oracle SP written to account for various error type and how to address them for each error and also pull user contact email for storing into a table
* Oracle table created to store SP call results 
* Oracle Trigger added to increment counter (keep track of how many time the automation has run on specific audit result - as to not spam users after a certain time emailed) - this value is then used as one of the condition in the queries used by the automation (ie only grab records where count <= 5)

Task Scheduler(On automation server):
* Set to run at an interval

Root:

![image](https://user-images.githubusercontent.com/3849132/169645007-99b32d3b-4056-48db-a9a7-d9c502104a07.png)

Powershell dir setup:

![image](https://user-images.githubusercontent.com/3849132/169644094-aa01b933-2a3a-4a21-93d1-5e1ce16b0aad.png)
