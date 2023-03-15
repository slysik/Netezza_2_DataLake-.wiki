Welcome to the Netezza_2_DataLake- wiki!


Deployment Guide
Please follow the steps below to set up the Azure environment

Step 1: Download Files
Clone or download this repository and navigate to the project's root directory.

Step 2: Security Access
Step 2.1: Add Azure Synapse to Azure Key Vault
Go to the Key Vault that was created in the previous step
Click Access policies, click + Create, under "Secret permissions" select Get and List and click Next
Search for your Synapse Workspace name to be added to the Key vault and click Next
Select "Review + create" and save the changes made.
Repeat steps 2-4 to add grant yourselft Get, List and Set permissions
Step 2.2 Add Secrets to Azure Key Vault
The button below will deploy secrets into the Azure Key Vault you are using for this solution:
