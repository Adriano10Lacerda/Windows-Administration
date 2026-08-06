# ☁️ Microsoft Entra ID Administration

Enterprise guide for Microsoft Entra ID (Azure Active Directory), identity management, authentication, and security best practices.

---

# What is Microsoft Entra ID?

Microsoft Entra ID (formerly Azure Active Directory) is Microsoft's cloud-based identity and access management service.

It provides secure authentication, authorization, identity protection, and access management for cloud and hybrid environments.

---

# Key Features

- Identity Management
- Single Sign-On (SSO)
- Multi-Factor Authentication (MFA)
- Conditional Access
- Self-Service Password Reset (SSPR)
- Device Management
- Application Management
- Hybrid Identity

---

# Daily Administrative Tasks

- Create users
- Assign licenses
- Reset passwords
- Unlock accounts
- Configure MFA
- Manage groups
- Assign administrative roles
- Manage devices

---

# Common PowerShell Commands

## Connect to Microsoft Graph

```powershell
Connect-MgGraph
```

---

## List Users

```powershell
Get-MgUser
```

---

## List Groups

```powershell
Get-MgGroup
```

---

# Best Practices

- Enable Multi-Factor Authentication
- Apply Conditional Access Policies
- Follow Least Privilege Principle
- Review inactive accounts regularly
- Monitor sign-in logs

---

# Real-World Experience

Typical enterprise administration tasks include:

- User provisioning
- License assignment
- Password resets
- MFA configuration
- Device registration
- Identity troubleshooting

---

# References

Microsoft Learn

https://learn.microsoft.com/entra/
