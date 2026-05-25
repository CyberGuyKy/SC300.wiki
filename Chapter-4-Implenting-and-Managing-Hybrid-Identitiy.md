## Step 1 create On-Prem AD within Azure VM

# Setup Billing Budget

<img width="1172" height="1092" alt="image" src="https://github.com/user-attachments/assets/fb279eff-8e24-498e-b2c7-73463d77e88b" />

<img width="1278" height="149" alt="image" src="https://github.com/user-attachments/assets/6271af8d-f095-441d-8957-efd8330eaf7c" />

**Create VM**

<img width="2536" height="1235" alt="image" src="https://github.com/user-attachments/assets/e8c5408d-ffba-4908-abe6-6d4f26b71f38" />
  
---


**Powershell as Admin**

<img width="1298" height="906" alt="image" src="https://github.com/user-attachments/assets/7c055154-1dcd-4e6e-a1f2-8da6a28abdb8" />

install-windowsfeature -name -ad-domain-services -includemanagementtools

<img width="1345" height="761" alt="image" src="https://github.com/user-attachments/assets/bb8bd42d-8b3f-4a4d-999b-a86664c61035" />

## Add Users with powershell

<img width="1323" height="333" alt="image" src="https://github.com/user-attachments/assets/f4f4ebef-e6e2-410e-bb27-8a75d4085f1d" />
 

**Issue with syntax, users saved, some attributes did not.  Add userprincipalname and emailaddress**

<img width="1878" height="620" alt="image" src="https://github.com/user-attachments/assets/7b20d219-3181-4daa-8c9d-622ee5686a15" />

**UPN did not match, update UPN to match entra ID Domain**

<img width="960" height="172" alt="image" src="https://github.com/user-attachments/assets/630f54d5-b8e8-4e90-b588-60f5389e18f8" />

<img width="1324" height="362" alt="image" src="https://github.com/user-attachments/assets/1ccae600-da5a-49e3-852c-e4291eea843f" />

**Add Hybrid Identity Administrator role to my global admin account**

<img width="907" height="1037" alt="image" src="https://github.com/user-attachments/assets/be14dcf5-450d-4998-bf9f-fa17210970b3" />

**Download Entra on VM and follow express settings**

<img width="1319" height="929" alt="image" src="https://github.com/user-attachments/assets/41f788d2-f787-4729-9310-b2e7ea91d008" />

**UPNS match so local domain isnt needed**

<img width="1309" height="921" alt="image" src="https://github.com/user-attachments/assets/afe769d8-5f2b-4a66-8149-de85b10d7de9" />















