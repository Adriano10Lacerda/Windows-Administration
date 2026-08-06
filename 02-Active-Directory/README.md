# 👥 Active Directory Administration

Enterprise Active Directory administration guide, user management, security, and best practices.

---

# What is Active Directory?

Active Directory (AD) is Microsoft's directory service used to manage users, computers, groups, and security policies within an enterprise network.

It provides centralized authentication, authorization, and resource management.

---

# Main Features

- User Management
- Group Management
- Organizational Units (OU)
- Group Policy (GPO)
- Authentication
- Authorization
- Domain Services
- Security Policies

---

# Daily Administrative Tasks

- Create users
- Disable users
- Reset passwords
- Unlock accounts
- Create security groups
- Manage permissions
- Join computers to the domain
- Configure Organizational Units

---

# Common PowerShell Commands

## Get User

```powershell
Get-ADUser username
```

## Search User

```powershell
Get-ADUser -Filter *
```

## Reset Password

```powershell
Set-ADAccountPassword
```

## Unlock User

```powershell
Unlock-ADAccount
```

---

# Best Practices

- Apply the Principle of Least Privilege
- Use Security Groups
- Document Organizational Units
- Regularly review inactive accounts
- Enable auditing

---

# Real-World Experience

Enterprise Active Directory administration commonly includes:

- User provisioning
- Password resets
- Account unlocks
- Permission management
- Security group administration
- User troubleshooting

---

# References

Microsoft Learn

https://learn.microsoft.com/windows-server/identity/ad-ds/
