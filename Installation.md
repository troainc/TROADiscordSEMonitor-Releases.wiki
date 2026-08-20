This guide covers installing the **TROA Discord SE Monitor** for use with a **Space Engineers Dedicated Server** and Discord.

---

## Before You Begin

Before installing the monitor:

* Verify your Space Engineers Dedicated Server is installed and operational.
* Ensure you have administrative access to the server.
* Download only official TROA Discord SE Monitor releases.
* Have access to the Discord server where the integration will operate.
* Back up any existing monitor installation before upgrading.

For complete requirements, see [[System-Requirements]].

---

## 1. Download the Release

Download the latest stable release of the **TROA Discord SE Monitor** from the project's official GitHub Releases section.

For production servers, use a stable release unless you specifically need to test a development or pre-release version.

---

## 2. Create an Installation Directory

Create a dedicated directory for the monitor.

Example:

```text
C:\TROA\SEMonitor\
```

Keeping the monitor separate from the Space Engineers Dedicated Server installation makes upgrades, backups, and troubleshooting easier.

---

## 3. Extract the Application

If the release is distributed as an archive:

1. Download the release.
2. Extract the complete archive.
3. Place all included files in the installation directory.
4. Do not remove included DLLs, configuration files, or dependencies.

Example:

```text
C:\TROA\SEMonitor\
```

---

## 4. Configure the Application

Before starting the monitor, review its configuration.

Configuration may include:

* Space Engineers server information
* Server paths
* Discord bot configuration
* Discord Guild/Server ID
* Discord Channel IDs
* Monitoring settings
* Logging settings
* Application behavior

See [[Configuration]].

---

## 5. Configure Discord

If Discord integration is enabled, configure the Discord application or bot before starting the monitor.

See [[Discord-Setup]].

Never publish your Discord bot token.

---

## 6. Configure Space Engineers

Verify the monitor is configured for the correct Space Engineers Dedicated Server instance.

See [[Space-Engineers-Setup]].

---

## 7. Start the Monitor

Launch the monitor using the executable or startup method included with your release.

For the first launch, starting the application manually is recommended so startup messages and errors can be observed.

---

## 8. Verify Operation

After startup, verify:

* The application starts without critical errors.
* Configuration loads successfully.
* Discord connectivity works.
* The Space Engineers server can be detected or monitored.
* Expected monitoring information appears.
* Logs do not contain recurring critical errors.

---

## Upgrading an Existing Installation

Before upgrading:

1. Stop the monitor.
2. Back up the installation.
3. Back up configuration files.
4. Review [[Release-Notes]].
5. Install the new version.
6. Verify configuration compatibility.
7. Start the monitor.
8. Confirm normal operation.

See [[Updating]] for detailed instructions.

---

## Problems?

See [[Troubleshooting]] and [[FAQ]].

---

**Next:** [[System-Requirements]]
