# Securities
securities-basics


Security is one of the most important areas in:

- DevOps
- Cloud
- Kubernetes
- CI/CD
- Production systems

Goal:

```
Protect applications, servers, data, and infrastructure
```

---

# 1. What is Security in DevOps?

Security means protecting:

- Servers
- Applications
- Networks
- Containers
- Cloud infrastructure

---

# 2. Important Security Areas

|Area|Purpose|
|---|---|
|Authentication|Verify identity|
|Authorization|Control permissions|
|Encryption|Protect data|
|Network Security|Protect traffic|
|Secrets Management|Protect passwords/keys|

---

# 3. Authentication vs Authorization

|Authentication|Authorization|
|---|---|
|Who are you?|What can you access?|
|Login verification|Permission control|

---

## Example

```
Login with password → AuthenticationAccess admin page → Authorization
```

---

# 4. SSH Security

SSH provides secure remote server access.

---

## Generate SSH Key

```
ssh-keygen
```

---

## Connect Server

```
ssh user@server-ip
```

---

## Best Practices

- Use SSH keys
- Disable root login
- Use strong passwords
- Change default ports

---

# 5. Linux File Permissions

Linux permissions protect files.

---

## Permission Types

|Permission|Meaning|
|---|---|
|r|Read|
|w|Write|
|x|Execute|

---

## Example

```
chmod 755 file.sh
```

---

## Permission Structure

```
Owner | Group | Others
```

---

# 6. Firewall Basics

Firewalls control network traffic.

---

## Linux Firewall (UFW)

```
ufw allow 22ufw deny 80ufw status
```

---

## Cloud Firewalls

|Cloud|Firewall|
|---|---|
|Amazon Web Services|Security Groups|
|Microsoft Azure|NSG|

---

# 7. HTTPS & TLS

HTTPS secures web traffic using TLS/SSL.

---

## Flow

```
Browser   ↓Encrypted Connection   ↓Server
```

---

## Benefits

- Data encryption
- Secure communication
- Prevent data theft

---

# 8. Secrets Management

Secrets = sensitive information.

Examples:

- Passwords
- API keys
- Tokens
- Certificates

---

## Best Practice

```
Never hardcode secrets in code
```

---

## Kubernetes Secret Example

```
kind: Secret
```

---

# 9. IAM Security

IAM controls cloud permissions.

---

## IAM Best Practices

- Least privilege access
- Use roles instead of root user
- Enable MFA
- Rotate keys regularly

---

# 10. Container Security

Containers also need security.

---

## Risks

- Vulnerable images
- Running as root
- Open ports

---

## Best Practices

- Use trusted images
- Scan Docker images
- Avoid privileged containers

---

# 11. Kubernetes Security

Important Kubernetes security areas:

|Area|Purpose|
|---|---|
|RBAC|Access control|
|Network Policies|Traffic control|
|Secrets|Sensitive data|
|Pod Security|Restrict containers|

---

# 12. RBAC (Role-Based Access Control)

Controls Kubernetes permissions.

---

## Example

```
Developer → Read accessAdmin → Full access
```

---

# 13. Network Security

Protect network communication.

---

## Common Security Measures

- Firewalls
- VPN
- Private subnets
- Security Groups

---

# 14. Vulnerability Scanning

Scans systems/images for security issues.

---

## Common Tools

|Tool|Purpose|
|---|---|
|Aqua Security Trivy|Container scanning|
|SonarQube|Code scanning|

---

# 15. DevSecOps

DevSecOps = Security integrated into DevOps.

---

## Flow

```
Code ↓Security Scan ↓Build ↓Deploy
```

---

# 16. Security in CI/CD

Security checks inside pipelines.

---

## Examples

- Dependency scanning
- Secret scanning
- Image scanning
- Code analysis

---

# 17. Important Security Commands

## File Permissions

```
chmod 755 file.shls -l
```

---

## SSH

```
ssh-keygenssh user@ip
```

---

## Firewall

```
ufw status
```

---

# 18. Important Interview Topics

1. Authentication vs authorization
2. SSH security
3. Linux permissions
4. HTTPS/TLS basics
5. IAM best practices
6. Secrets management
7. Container security
8. Kubernetes RBAC
9. DevSecOps
10. Vulnerability scanning


# Security Basics — Important Interview Topics (Simple & Reliable)

---

# 1. Authentication vs Authorization

|Authentication|Authorization|
|---|---|
|Verifies identity|Controls access|
|"Who are you?"|"What can you access?"|

---

## Example

```
Login with username/password → AuthenticationAccess admin dashboard → Authorization
```

---

# 2. SSH Security

SSH provides secure remote server access.

---

## Generate SSH Key

```
ssh-keygen
```

---

## Connect Server

```
ssh user@server-ip
```

---

## Best Practices

- Use SSH keys instead of passwords
- Disable root login
- Enable MFA if possible
- Use strong passwords
- Limit SSH access

---

# 3. Linux Permissions

Linux permissions secure files/directories.

---

## Permission Types

|Permission|Meaning|
|---|---|
|r|Read|
|w|Write|
|x|Execute|

---

## Example

```
chmod 755 file.sh
```

---

## Permission Structure

```
Owner | Group | Others
```

---

## Common Commands

```
ls -lchmodchown
```

---

# 4. HTTPS/TLS Basics

HTTPS = secure HTTP using TLS/SSL encryption.

---

## Flow

```
Browser   ↓TLS Handshake   ↓Encrypted Communication   ↓Server
```

---

## Benefits

- Encrypts data
- Prevents data theft
- Secures communication

---

## Ports

|Protocol|Port|
|---|---|
|HTTP|80|
|HTTPS|443|

---

# 5. IAM Best Practices

IAM controls permissions in Amazon Web Services.

---

## Best Practices

- Follow least privilege principle
- Use IAM roles instead of root account
- Enable MFA
- Rotate access keys
- Avoid shared accounts

---

## Example

```
Developer → Limited permissionsAdmin → Full permissions
```

---

# 6. Secrets Management

Secrets = sensitive information.

Examples:

- Passwords
- API keys
- Tokens
- Certificates

---

## Best Practices

```
Never hardcode secrets in source code
```

---

## Kubernetes Secret Example

```
kind: Secret
```

---

## Common Secret Tools

|Tool|Purpose|
|---|---|
|Kubernetes Secrets|Cluster secrets|
|HashiCorp Vault|Secret management|

---

# 7. Container Security

Containers also require security.

---

## Risks

- Vulnerable images
- Open ports
- Running containers as root

---

## Best Practices

- Use official images
- Scan Docker images
- Use minimal base images
- Avoid privileged containers

---

## Example

```
Use alpine images for smaller attack surface
```

---

# 8. Kubernetes RBAC

RBAC = Role-Based Access Control.

Controls Kubernetes permissions.

---

## Example

```
Developer → Read-only accessAdmin → Full cluster access
```

---

## Components

|Component|Purpose|
|---|---|
|Role|Defines permissions|
|RoleBinding|Assigns permissions|

---

# 9. DevSecOps

DevSecOps = integrating security into DevOps.

---

## Flow

```
Code ↓Security Scan ↓Build ↓Deploy
```

---

## Security Checks

- Dependency scanning
- Secret scanning
- Container scanning
- Code analysis

---

# 10. Vulnerability Scanning

Detects security weaknesses.

---

## Common Tools

|Tool|Purpose|
|---|---|
|Aqua Security Trivy|Container scanning|
|SonarQube|Code analysis|

---

## Example

```
Scan Docker image for vulnerabilities
```

---

# 19. Real Production Security Flow

```
User ↓HTTPS ↓Load Balancer ↓Firewall ↓Application ↓Database
```

---

# 20. Best Learning Order

1. Linux permissions
2. SSH security
3. Firewalls
4. HTTPS/TLS
5. IAM basics
6. Secrets management
7. Docker security
8. Kubernetes security
9. Vulnerability scanning
10. DevSecOps
