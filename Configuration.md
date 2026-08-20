This page provides an overview of configuring the **TROA Discord SE Monitor**.

Configuration options may vary by release.

---

## Before Editing Configuration

Stop the monitor before making significant configuration changes unless the documentation for your version specifically states that live configuration changes are supported.

Create a backup before editing configuration files.

Example:

```text
C:\TROA\Backups\SEMonitor\
```

---

## Configuration Areas

The monitor may require configuration for:

* Application behavior
* Space Engineers server information
* Discord integration
* Discord channels
* Logging
* Monitoring
* Server paths
* Update behavior
* Optional features

---

## Space Engineers Configuration

Verify that all configured server information points to the intended Space Engineers Dedicated Server.

See:

[[Space-Engineers-Setup]]

---

## Discord Configuration

Discord integration may require information including:

```text
Bot Token
Guild / Server ID
Channel ID
```

Additional Discord settings may be required depending on the installed release.

See:

[[Discord-Setup]]

---

## Discord Bot Token

Treat the Discord bot token as a password.

Never:

* Post it in Discord.
* Upload it in screenshots.
* Include it in public GitHub issues.
* Commit it to a public repository.
* Include it in public log files.

If exposed, regenerate the token immediately.

---

## Server and Channel IDs

Discord uses numeric identifiers for servers, channels, users, and other objects.

When configuring the monitor, verify that each ID corresponds to the correct Discord resource.

Using an incorrect Channel ID can cause messages to appear in the wrong location or prevent the monitor from posting.

---

## Paths

If the monitor requires filesystem paths, verify:

* The path exists.
* The account running the monitor can access it.
* The path points to the correct Space Engineers instance.
* The value does not contain accidental spaces or invalid characters.

---

## Logging

Logging is important for troubleshooting.

Where supported, configure enough logging to identify:

* Startup failures
* Discord connection problems
* Space Engineers communication failures
* Configuration errors
* Unexpected application exceptions

Do not publicly share logs without reviewing them for credentials or sensitive information.

---

## Testing Configuration

After making changes:

1. Save the configuration.
2. Start the monitor.
3. Watch startup output.
4. Verify Discord connectivity.
5. Verify Space Engineers connectivity.
6. Check application logs.
7. Confirm expected monitoring behavior.

Change one major setting at a time when troubleshooting.

---

## Backup Configuration

Maintain a secure backup of known-good configuration.

A backup can significantly reduce recovery time after:

* Failed upgrades
* Accidental configuration changes
* Server migrations
* Storage failures
* Application corruption

Remember that configuration backups may contain credentials.

---

## Configuration Problems

If the application fails after a configuration change:

1. Stop the monitor.
2. Review the most recent changes.
3. Check logs.
4. Restore the last known-good configuration if necessary.
5. Restart the monitor.
6. Review [[Troubleshooting]].

---

**Previous:** [[System-Requirements]]

**Next:** [[Discord-Setup]]
