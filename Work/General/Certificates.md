# Create/Replace app certificates
1. [Create and upload new client certificate](https://docs.microsoft.com/en-us/azure/cosmos-db/certificate-based-authentication)     
    - [PowerShell script](https://bitbucket.org/ncleg/scripts/src/master/Certificate%20Update.ps1)  
    - Retain the name of the existing certificate (if recreating).         
2.  Export the certificate from the Personal section of the user certificates store:     
    - Create a new entry in LastPass:         
        - Generate a new password for importing and exporting the certificate into certificate stores.             
        - Zip the certificate (.pfx) and attach it to the LastPass entry.             
3. On all computers that need to run as the Azure App:     
    - Delete the old certificate from the computer certificate store.         
    - Install the certificate in the Personal section of the computer certificate store.         
        - Select the option to store the private key for later export.             
    - Modify the private key permission to grant access to all accounts that need to access the certificate (permissions listed below).         
    - Move the certificate to the Trusted Publishers section of Computer Certificates.         
4. Verify that applications can authenticate using the new certificate (may take > 5 minutes before Azure accepts logins using the new certificate).     
5. Delete the old certificate from the application in Azure > App Registrations.     
6. Delete the certificate generated in step #1 from the Personal section of the user certificate store.

[[Installing Fiscal Note Certificate]]