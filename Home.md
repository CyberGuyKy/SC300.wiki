## SC-300 Study and Skill Documentation

I will be documenting the learning path outlined in **Microsoft Identity and Access Administrator: SC-300 Exam Guide Second Edition**

<img width="800" height="1000" alt="image" src="https://github.com/user-attachments/assets/216b2dbc-ae88-4fac-aa38-b72802cc187b" />

<img width="651" height="595" alt="image" src="https://github.com/user-attachments/assets/a440714e-8742-40ee-8bd0-0bf156246a19" />

# Azure Hierarchy & Tenant Structure

## Overview

Azure has two distinct planes that work together but are managed separately:

| Plane | Technology | Controls |
|---|---|---|
| **Identity plane** | Microsoft Entra ID (tenant) | Who you are — users, groups, apps, managed identities |
| **Resource plane** | Azure subscription | What you have — VMs, storage, networking, billing |

---

## The Full Hierarchy

```
Entra Tenant (kyledhughes86gmail.onmicrosoft.com)
│
│   Identity objects live here:
│   ├── Users (admin, wearp, dholliday, etc.)
│   ├── Groups
│   ├── App registrations
│   ├── Enterprise applications
│   ├── Managed identities
│   └── Conditional Access policies
│
└── Trusts and manages identity for:
    │
    └── Subscription (IAM)
        │
        │   Billing boundary — all costs roll up here
        │
        ├── Management Groups (optional)
        │       Apply policy and RBAC across multiple subscriptions
        │
        ├── Resource Group: KyNetPrimary
        │   ├── Virtual Machine — KyNet (Windows Server 2022)
        │   ├── Storage Account — kynetfileshare
        │   ├── Key Vault — KyVault9000
        │   ├── Virtual Network — auto-created with VM
        │   └── Managed Identity — KyNetUserIdentity
        │
        └── Resource Group: (example-rg)
            ├── App Service
            ├── SQL Database
            └── Log Analytics Workspace
```

---

## Tier Definitions

### Tenant
- Your Entra ID directory
- The identity boundary for your entire organization
- One tenant per organization (typically)
- All users, groups, apps, and policies live here
- Example: `kyledhughes86gmail.onmicrosoft.com`

### Management Groups
- Optional grouping layer **above** subscriptions
- Used in large enterprises to apply Azure Policy and RBAC at scale
- Example groups: Production, Dev/Test, Sandbox
- Permissions assigned here inherit down to all subscriptions below

### Subscription
- The **billing boundary** — all costs roll up here
- Every Azure resource belongs to exactly one subscription
- A subscription trusts exactly **one** Entra tenant for identity
- One tenant can trust **multiple** subscriptions
- Example: `IAM` subscription

### Resource Group
- A logical container inside a subscription
- Groups related resources together by lifecycle and management
- Deleting a resource group deletes everything inside it
- Resources in different resource groups can still communicate
- Example: `KyNetPrimary`

### Resources
- The actual Azure services: VMs, storage accounts, key vaults, etc.
- Every resource belongs to exactly **one** resource group
- Can interact with resources in other resource groups and subscriptions

---

## Two Permission Systems

This is a critical SC-300 concept — Azure has two separate permission systems:

### Entra ID Roles (Identity Plane)
- Control who can manage **Entra ID objects**
- Examples: Global Administrator, User Administrator, Hybrid Identity Administrator
- Assigned in **Entra Admin Center → Roles and administrators**
- Scope is tenant-wide

### Azure RBAC Roles (Resource Plane)
- Control who can manage **Azure resources**
- Examples: Owner, Contributor, Reader, Key Vault Secrets Officer
- Assigned in **portal.azure.com → Resource → Access Control (IAM)**
- Can be scoped to management group, subscription, resource group, or individual resource

### Key Rule

> Being a **Global Admin** in Entra ID does **not** automatically make you an **Owner** of an Azure subscription. These are two separate permission systems.

However, a Global Admin can **elevate** themselves to User Access Administrator on all subscriptions if needed via:
**Entra Admin Center → Properties → Access management for Azure resources**

---

## Inheritance Model

Permissions assigned at a higher scope inherit downward:

```
Management Group  ← assign here = applies to ALL subscriptions below
    └── Subscription  ← assign here = applies to ALL resource groups below
            └── Resource Group  ← assign here = applies to ALL resources below
                    └── Resource  ← assign here = applies to this resource only
```

**Example:**
Assigning `Contributor` at the subscription level gives that user Contributor access to every resource group and resource within that subscription.

---

## Lab Environment Reference

| Component | Value |
|---|---|
| **Tenant** | kyledhughes86gmail.onmicrosoft.com |
| **Subscription** | IAM |
| **Resource Group** | KyNetPrimary |
| **Domain Controller VM** | KyNet (Standard D2s v3, East US) |
| **AD Domain** | kynet.local |
| **Entra Connect** | Installed on KyNet, syncing to tenant |
| **Storage Account** | kynetfileshare (AD DS + Entra Kerberos) |
| **Key Vault** | KyVault9000 |
| **User Assigned Identity** | KyNetUserIdentity |
| **Synced Users** | wearp, dholliday, vearp, mearp, jringo |

---

## Related Concepts

- **Hybrid Identity** — on-prem AD (kynet.local) synced to Entra ID via Entra Connect
- **Managed Identity** — Azure resource identity that eliminates credential storage
- **Key Vault** — centralized secret storage accessed via managed identity tokens
- **IMDS endpoint** — `169.254.169.254` — Azure Instance Metadata Service, used by VMs to get managed identity tokens


Entra Tenant (kyledhughes86gmail.onmicrosoft.com)
│
│   Identity objects live here:
│   ├── Users (admin, wearp, dholliday, etc.)
│   ├── Groups
│   ├── App registrations
│   ├── Enterprise applications
│   ├── Managed identities
│   └── Conditional Access policies
│
└── Trusts and manages identity for:
    │
    └── Subscription (IAM)
        │
        │   Billing boundary — all costs roll up here
        │
        ├── Management Groups (optional)
        │       Apply policy and RBAC across multiple subscriptions
        │
        ├── Resource Group: KyNetPrimary
        │   ├── Virtual Machine — KyNet (Windows Server 2022)
        │   ├── Storage Account — kynetfileshare
        │   ├── Key Vault — KyVault9000
        │   ├── Virtual Network — auto-created with VM
        │   └── Managed Identity — KyNetUserIdentity
        │
        └── Resource Group: (example-rg)
            ├── App Service
            ├── SQL Database
            └── Log Analytics Workspace