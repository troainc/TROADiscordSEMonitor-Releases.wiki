This page describes the general requirements for running the **TROA Discord SE Monitor**.

Exact requirements may change between releases. Always review [[Release-Notes]] before upgrading.

---

## Operating Environment

The monitor is intended to operate in an environment capable of managing or communicating with a **Space Engineers Dedicated Server**.

Before installation, verify that the host system:

* Is stable and fully updated.
* Has sufficient resources for the monitor and Space Engineers environment.
* Has reliable network connectivity.
* Can communicate with Discord when Discord integration is enabled.
* Has permission to access required server files or services.

---

## Space Engineers Dedicated Server

A functioning Space Engineers Dedicated Server should be configured before troubleshooting monitor connectivity.

Verify that:

* The server starts successfully.
* The intended world loads correctly.
* Server configuration is valid.
* Required server files are accessible.
* The server remains stable without the monitor running.

If Space Engineers itself is failing, resolve that problem before troubleshooting the monitor.

---

## Network Requirements

The host must have outbound network access when Discord integration or other network-connected functionality is enabled.

Administrators should review:

* Windows Firewall
* Network firewalls
* Security software
* Proxy configuration
* Hosting-provider firewall rules
* Required Space Engineers connectivity

Do not disable security controls unnecessarily.

---

## Discord Requirements

For Discord functionality you may need:

* A Discord account
* Permission to manage applications or bots
* Permission to invite the bot
* Access to the target Discord server
* Required channel permissions
* Discord Guild/Server ID
* Discord Channel IDs
* Bot authentication token

See [[Discord-Setup]].

---

## File Permissions

The account running the monitor should have access only to the files and directories required for operation.

Depending on configuration, this may include:

* Monitor installation directory
* Configuration files
* Log directories
* Space Engineers files
* Backup or temporary directories

Avoid granting excessive permissions when they are unnecessary.

---

## Storage

Maintain sufficient free storage for:

* Application files
* Configuration
* Logs
* Updates
* Backups

Logs should be periodically reviewed and archived or removed according to your server-management practices.

---

## Security

Protect all credentials associated with the monitor.

Never publicly expose:

```text
Discord Bot Tokens
API Keys
Passwords
Authentication Tokens
Private Server Credentials
Sensitive Configuration Files
```

If a credential becomes public, revoke or rotate it immediately.

---

## Version-Specific Requirements

Individual releases may introduce new dependencies or requirements.

Always check:

[[Release-Notes]]

before installing a newer version.

---

**Previous:** [[Installation]]

**Next:** [[Configuration]]
