# System Assigned Identity

**I ran the following command in CLI againt my existing VM that I simply followed the Azure guide to create.  It shows that it is a System Assigned Identity**

<img width="1735" height="440" alt="image" src="https://github.com/user-attachments/assets/3059e2fc-8e24-48fd-ae71-d026ce7f17b9" />

# User Assigned Identity 

<img width="1409" height="588" alt="image" src="https://github.com/user-attachments/assets/d7832f80-81bf-4e35-bf84-63f09c5d60cc" />


<img width="921" height="512" alt="image" src="https://github.com/user-attachments/assets/c28eea55-62d7-4538-87f2-30f86838d095" />

<img width="714" height="636" alt="image" src="https://github.com/user-attachments/assets/22f99cea-6d32-46a4-a7db-3d5e6b423b18" />

**ASSIGN USER CREATED IDENTITY TO EXISTING VM**

**EVEN IF I DELETE THE VM THE IDENTITY WILL STILL EXIST**

<img width="1804" height="1164" alt="image" src="https://github.com/user-attachments/assets/5bbe7b38-c6bd-405d-9300-e8bad9ce7a5d" />

<img width="2510" height="1331" alt="image" src="https://github.com/user-attachments/assets/d8cfc0bb-0463-484f-8369-a030932b16d3" />

**BOTH IDENTITIES SHOW IN CLI NOW**

<img width="2166" height="421" alt="image" src="https://github.com/user-attachments/assets/d7d2ee23-3f81-4551-ad8a-539e6f1a40bd" />


# CLI AND PS METHODS

<img width="907" height="473" alt="image" src="https://github.com/user-attachments/assets/6a8f9cbc-8647-42e6-af7c-e96783219696" />

# Key Vault

**IN ORDER FOR THE IDENTITY TO ACCESS SECRETS IN THE KEY VAULT WE FIRST HAVE TO CREATE A KEY VAULT**

<img width="814" height="256" alt="image" src="https://github.com/user-attachments/assets/cd34c28e-6219-4b9a-98b4-e8e50a174d31" />

<img width="1202" height="1247" alt="image" src="https://github.com/user-attachments/assets/3a3a02f9-2eb8-40e5-bf8d-524069b9a938" />

<img width="999" height="807" alt="image" src="https://github.com/user-attachments/assets/ef62572e-35ab-49e5-a72e-1ba0d672c652" />

<img width="761" height="1169" alt="image" src="https://github.com/user-attachments/assets/a535d00c-c173-47e3-9522-4b06309f7a6b" />

<img width="1114" height="749" alt="image" src="https://github.com/user-attachments/assets/6034c411-0a76-49a2-a7e1-208d09828390" />

<img width="796" height="307" alt="image" src="https://github.com/user-attachments/assets/3111685b-588c-42cd-9243-6f92e3cadcbe" />


**GO TO RESOURCE, ADD ROLE - KEY VAULT SECRETS USER, ASSIGN TO VM**

<img width="2534" height="1066" alt="image" src="https://github.com/user-attachments/assets/9f83987a-0458-4f28-8e4b-55c65905212e" />

## Store Secret in Key Vault

<img width="409" height="996" alt="image" src="https://github.com/user-attachments/assets/7b8f5bfb-471f-4f20-9596-ad2f931a25b6" />

<img width="1984" height="1247" alt="image" src="https://github.com/user-attachments/assets/b41eca99-5714-4209-ac05-51a5d04e0fc7" />

**MAKE SURE PROPER ROLE IS ASSIGNED TO ADD SECRETS**

<img width="1302" height="918" alt="image" src="https://github.com/user-attachments/assets/ad20c43d-0e67-42c9-ba1f-32d50dbcd0a6" />

<img width="1838" height="879" alt="image" src="https://github.com/user-attachments/assets/df318eec-3d44-4337-bd7f-003c5c02e551" />

<img width="1850" height="961" alt="image" src="https://github.com/user-attachments/assets/4b9947de-f463-47a9-ac55-c9dbe4329614" />

<img width="1648" height="668" alt="image" src="https://github.com/user-attachments/assets/413f6c87-4f5f-4feb-840f-55a0b8007279" />


# Secret Created

<img width="1819" height="465" alt="image" src="https://github.com/user-attachments/assets/1e6e85c1-3767-40d6-bb32-51b5c59442ab" />


# Proof that everything works

## Identity Retrieved Token w/o credentails

**169.254.169.254 ip IS AZURE METADATA SERVICE

<img width="661" height="243" alt="image" src="https://github.com/user-attachments/assets/167eb726-4d55-41a8-b41d-25d5e3d5e0cd" />

## Token Authenticated to the Key Vault and retrieved Secret!

<img width="664" height="123" alt="image" src="https://github.com/user-attachments/assets/20e716d3-f8d5-4acc-8958-a88279f4c6bf" />

<img width="741" height="365" alt="image" src="https://github.com/user-attachments/assets/a219642a-4268-4c72-9d4b-54114cd9dadb" />

<img width="731" height="702" alt="image" src="https://github.com/user-attachments/assets/9e71e596-8385-476e-8829-2cbcb14c8ab0" />















