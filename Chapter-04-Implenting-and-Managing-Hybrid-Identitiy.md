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

## Prepare to install Entra on VM

**Add Hybrid Identity Administrator role to my global admin account**

<img width="907" height="1037" alt="image" src="https://github.com/user-attachments/assets/be14dcf5-450d-4998-bf9f-fa17210970b3" />

**Download Entra on VM and follow express settings**

<img width="1319" height="929" alt="image" src="https://github.com/user-attachments/assets/41f788d2-f787-4729-9310-b2e7ea91d008" />

**UPNS match so local domain isnt needed**

<img width="1309" height="921" alt="image" src="https://github.com/user-attachments/assets/afe769d8-5f2b-4a66-8149-de85b10d7de9" />


**Sync Complete**

<img width="1299" height="914" alt="image" src="https://github.com/user-attachments/assets/b2d29a71-c043-4a85-a75c-4ac02686226a" />

# Sync complete - further configurations

**AD Users now in Entra ID!!!**

<img width="704" height="541" alt="image" src="https://github.com/user-attachments/assets/276d4c62-c1e9-4d73-916c-ff21c25b979c" />


<img width="1300" height="926" alt="image" src="https://github.com/user-attachments/assets/d8832763-dade-47d9-9195-af70dfc0a011" />

**may want to filter out any privileged groups or service accounts**

<img width="1306" height="930" alt="image" src="https://github.com/user-attachments/assets/3ea0b038-e0b0-4a33-8fa6-eb7904fd3241" />

## Synchronization rules editor

<img width="1211" height="1039" alt="image" src="https://github.com/user-attachments/assets/c949ef34-a5a1-40a4-9528-2d62956a81ed" />

**Add inbound rule example**

This can exclude users or groups with certain criteria so you dont have to sync everything

<img width="1392" height="921" alt="image" src="https://github.com/user-attachments/assets/9b76033e-cc3b-4dc9-b077-6b4f82573024" />


<img width="1372" height="914" alt="image" src="https://github.com/user-attachments/assets/422fc6d5-33ca-446c-b26f-88cec648225c" />

<img width="1382" height="912" alt="image" src="https://github.com/user-attachments/assets/6b9f1fcc-d59c-4f42-84d5-308ab18f1cd0" />


## Implementing Entra Connect and Cloud Sync

**Download Cloud Sync on-prem agent**

<img width="1706" height="788" alt="image" src="https://github.com/user-attachments/assets/65a3c834-d2f1-4289-930d-30557cb2dab3" />

<img width="725" height="489" alt="image" src="https://github.com/user-attachments/assets/355e5379-ac88-46e7-a9aa-cc381ce7ca31" />


**Set up group managed service account**

<img width="1310" height="913" alt="image" src="https://github.com/user-attachments/assets/f44cec43-d599-4d7f-bcf2-3b74ee6d1fc8" />

**Provisioning Agent Config**

<img width="1302" height="914" alt="image" src="https://github.com/user-attachments/assets/26e8ea7d-8b53-448e-aabd-311a37e477b1" />

# Provision Configuration within Entra - Cloud Sync

**New Configuration**

<img width="2009" height="830" alt="image" src="https://github.com/user-attachments/assets/24a6eaae-eca8-49d5-a79e-7617c74a0a68" />

## Password Hash Sync

**Connect Sync > Change user sign in**

<img width="1312" height="938" alt="image" src="https://github.com/user-attachments/assets/a53d3a55-3230-474f-a492-54bd2a3c2c6b" />

**Install and import Microsoft Graph MgGraph**

<img width="986" height="89" alt="image" src="https://github.com/user-attachments/assets/590f6c58-eeb5-4d38-b5c1-4e80a5436b18" />


**enter code, avoid WAM error**

<img width="899" height="483" alt="image" src="https://github.com/user-attachments/assets/7a1e1eb6-66e6-4d73-98e8-4446457cb2f7" />

<img width="1324" height="93" alt="image" src="https://github.com/user-attachments/assets/be2ddced-e9f9-4a7a-81af-efbfeb6a1fb4" />


<img width="695" height="977" alt="image" src="https://github.com/user-attachments/assets/b2f8ee77-9b13-4f30-877d-18763961a8fe" />


<img width="1328" height="357" alt="image" src="https://github.com/user-attachments/assets/c9b576f3-dd3f-48af-abb4-c9666521c0f9" />


**Because of the sync, the cloud passwords are set to never expire, so expired AD PWs could still work on the cloud.  This is a compliance risk.  The above commands will force the cloud to adhere to AD password policies.**

**If you flag on-prem password reset "$onpremsync.features.userforcepasswordchangeonlogonenabled = $true" it will sync to entra as well**







