# OWASP Top 10 (2025) – TryHackMe Writeup

This repository contains my walkthrough and learning notes for the **OWASP Top 10 (2025) room on TryHackMe**.
The room demonstrates the most critical web security risks according to OWASP and provides practical exploitation exercises.

Platform: **TryHackMe**
Category: **Web Security / OWASP Top 10**
Difficulty: **Beginner – Intermediate**

---

# 1. Broken Access Control

### Description

Broken Access Control occurs when users can access resources or perform actions that they are not authorized to do. This happens when access restrictions are not properly enforced on the server side.

Attackers can manipulate URLs, parameters, or requests to access restricted functionality such as admin panels, other users' data, or protected files.

### Demonstration

In this challenge, the application did not properly verify user privileges. By modifying the URL path, it was possible to access restricted resources.

Example approach:

* Identify restricted pages
* Modify URL parameters
* Access resources without authentication

### Flag

```
THM{your_flag_here}
```

---

# 2. Cryptographic Failures

### Description

Cryptographic Failures occur when sensitive data such as passwords, credit card numbers, or personal information is not properly encrypted or protected.

Common causes include:

* Using weak encryption algorithms
* Storing passwords in plain text
* Sending sensitive data over HTTP instead of HTTPS

### Demonstration

The challenge revealed sensitive information that was improperly encrypted or stored.

Steps performed:

* Inspect application data
* Identify encoded or weakly protected data
* Decode or retrieve the sensitive information

### Flag

```
THM{your_flag_here}
```

---

# 3. Injection

### Description

Injection vulnerabilities occur when untrusted user input is interpreted as part of a command or query. This allows attackers to execute malicious commands on the database or system.

Common examples include:

* SQL Injection
* Command Injection
* LDAP Injection

### Demonstration

The application accepted user input without proper validation. By inserting malicious SQL queries, it was possible to retrieve sensitive information from the database.

Example payload:

```
' OR 1=1 --
```

### Flag

```
THM{your_flag_here}
```

---

# 4. Insecure Design

### Description

Insecure Design refers to flaws in the application architecture that lead to security weaknesses. Even if the implementation is correct, a poor design can expose the system to attacks.

Examples include:

* Lack of rate limiting
* Weak authentication flows
* Poor security architecture

### Demonstration

The challenge demonstrated a system where security controls were not properly designed, allowing attackers to bypass protection mechanisms.

Steps:

* Analyze application workflow
* Identify missing protections
* Exploit the design flaw

### Flag

```
THM{your_flag_here}
```

---

# 5. Security Misconfiguration

### Description

Security Misconfiguration happens when systems are improperly configured. This can expose sensitive files, directories, or administrative interfaces.

Common examples:

* Default credentials
* Directory listing enabled
* Debug mode enabled

### Demonstration

The web server exposed sensitive configuration files that could be accessed directly through the browser.

Steps:

* Explore directories
* Identify misconfigured settings
* Access hidden resources

### Flag

```
THM{your_flag_here}
```

---

# 6. Vulnerable and Outdated Components

### Description

Applications often rely on third-party libraries or frameworks. If these components are outdated or contain vulnerabilities, attackers can exploit them.

Examples include:

* Using outdated frameworks
* Libraries with known CVEs

### Demonstration

The application used an outdated dependency that contained a known vulnerability.

Steps:

* Identify framework or software version
* Search vulnerability databases
* Exploit the known vulnerability

### Flag

```
THM{your_flag_here}
```

---

# 7. Identification and Authentication Failures

### Description

This vulnerability occurs when authentication mechanisms are improperly implemented.

Examples:

* Weak password policies
* Lack of account lockout
* Session management issues

### Demonstration

The login system allowed attackers to attempt multiple password guesses without restrictions.

Steps:

* Identify login functionality
* Perform password guessing or brute force
* Gain access to the system

### Flag

```
THM{your_flag_here}
```

---

# 8. Software and Data Integrity Failures

### Description

This vulnerability occurs when applications fail to verify the integrity of software updates or external data.

Examples include:

* Unsigned updates
* Dependency hijacking
* Insecure CI/CD pipelines

### Demonstration

The challenge showed how untrusted data could be executed by the system without verification.

### Flag

```
THM{your_flag_here}
```

---

# 9. Security Logging and Monitoring Failures

### Description

Security Logging and Monitoring Failures occur when applications do not properly record or monitor suspicious activities.

This allows attackers to perform malicious actions without being detected.

### Demonstration

The application did not log important security events, allowing attackers to repeatedly attempt attacks without detection.

### Flag

```
THM{your_flag_here}
```

---

# 10. Server-Side Request Forgery (SSRF)

### Description

SSRF occurs when an attacker can manipulate the server into making requests to unintended locations.

This can allow attackers to:

* Access internal services
* Retrieve sensitive data
* Scan internal networks

### Demonstration

The application allowed user input to control server-side requests. By modifying the request URL, internal resources could be accessed.

Example payload:

```
http://localhost/admin
```

### Flag

```
THM{your_flag_here}
