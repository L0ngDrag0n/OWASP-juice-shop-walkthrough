# Lab walkthrough and assessment notes

## Scope

The original report describes a local Docker deployment on Windows 11, with a browser used to assess the deliberately vulnerable Juice Shop application. The provided images are retained as evidence; this repository package has not rerun the lab.

## Assessment sequence

1. Confirm the storefront loads and establish the baseline ([Figure 1](../screenshots/01-storefront.png)).
2. Review the login input and compare the resulting administrator session with the intended authentication behavior ([Figure 2](../screenshots/02-login-input.png), [Figure 3](../screenshots/03-admin-login.png)). The supplied report attributes this to SQL injection. Use parameterized database queries and verify authentication failures safely.
3. Review the administration section and user directory ([Figure 4](../screenshots/04-administration.png)). This confirms access after administrator login, but a separate non-admin test is required to prove an independent authorization failure. Enforce server-side role and ownership checks.
4. Review the exposed directory listing ([Figure 5](../screenshots/05-ftp-directory.png)). Disable directory indexing and remove private backups from served directories. File names alone do not prove successful downloads.
5. Review the DOM XSS challenge completion ([Figure 6](../screenshots/06-dom-xss.png)). Use safe framework bindings, context-aware output encoding and a restrictive Content Security Policy.
6. Review the final scoreboard ([Figure 7](../screenshots/07-scoreboard.png)). Six challenges are recorded as solved; banners identify DOM XSS, Forgotten Developer Backup, Poison Null Byte and Score Board, while earlier screenshots show Login Admin and Admin Section.

## Defense plan

Prioritize authentication and authorization fixes, then remove exposed files and harden DOM rendering. Review password storage using a salted, adaptive algorithm; verify dependency risks against the actual installed version; and implement centralized security logging. The proposed architecture uses network segmentation, a firewall, IDS/IPS, access control, secure communications and SIEM monitoring. See the final CCP report for the risk matrix, security rules, designs and recovery plan.

## Evidence limits

The original assessment and slides contain additional claims about hashing, dependencies, business logic, monitoring and SSRF. These are preserved as source documents, not independently validated findings. No network performance benchmarks, IDS detection rates or live defense configurations are supplied. No remediation retest was performed for this repository package.
