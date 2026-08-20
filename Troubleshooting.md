This page covers common problems with the **TROA Discord SE Monitor**.

---

## Start With the Basics

Before changing configuration, verify:

* Space Engineers Dedicated Server is running.
* The monitor is installed completely.
* Configuration files exist.
* Required values are configured.
* Discord credentials are valid.
* Network connectivity is available.
* Required permissions are present.

---

## Monitor Will Not Start

Check:

1. Application files are complete.
2. Required dependencies are installed.
3. Configuration is valid.
4. The application has permission to access its directory.
5. Security software has not blocked required files.
6. Logs contain additional information.

---

## Discord Bot Is Offline

Check:

* Bot token
* Internet connectivity
* Discord configuration
* Guild/Server ID
* Application logs

If the token was regenerated, update the monitor configuration.

---

## Discord Bot Cannot Send Messages

Verify:

* Correct Channel ID
* View Channel permission
* Send Messages permission
* Category permissions
* Channel-specific permission overrides

---

## Monitor Cannot Find Space Engineers

Verify:

* Space Engineers Dedicated Server is running.
* Correct server instance is configured.
* Required paths are correct.
* Required permissions are available.
* The monitor version supports your configuration.

---

## Monitor Worked Before an Update

If a problem started immediately after updating:

1. Review [[Release-Notes]].
2. Check for configuration changes.
3. Compare old and new settings.
4. Review logs.
5. Test a rollback if necessary.

See [[Updating]].

---

## Configuration Errors

If the monitor fails after configuration changes:

1. Stop the monitor.
2. Restore the previous configuration.
3. Restart the monitor.
4. Confirm functionality.
5. Reapply changes individually.

Changing one setting at a time makes identifying problems easier.

---

## Network Problems

Check:

* Internet connectivity
* DNS resolution
* Windows Firewall
* Network firewall
* Hosting-provider firewall
* Proxy configuration
* Discord availability

Do not disable firewalls permanently as a troubleshooting method.

---

## Permission Problems

Verify the account running the monitor can access:

* Application directory
* Configuration
* Logs
* Required Space Engineers files

Use only the permissions necessary.

---

## Reading Logs

Logs are one of the most useful troubleshooting resources.

Look for:

```text
ERROR
WARNING
FAILED
EXCEPTION
TIMEOUT
UNAUTHORIZED
FORBIDDEN
```

Also review events immediately before an error.

---

## Before Reporting an Issue

Collect:

```text
Monitor Version:
Operating System:
Space Engineers Server Type:
Problem Description:
Steps to Reproduce:
Expected Result:
Actual Result:
Relevant Log Output:
Troubleshooting Already Attempted:
```

---

## Protect Sensitive Information

Before uploading logs, remove:

```text
Discord Bot Tokens
API Keys
Passwords
Authentication Tokens
Private Credentials
Personally Identifiable Information
```

Never post a Discord bot token in an issue.

---

## Still Need Help?

Check [[FAQ]] and [[Release-Notes]] before reporting a new issue.

---

**Previous:** [[Updating]]

**Next:** [[FAQ]]
