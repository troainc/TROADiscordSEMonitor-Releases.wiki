This page covers preparing your **Space Engineers Dedicated Server** for use with the TROA Discord SE Monitor.

---

## Before Connecting the Monitor

Verify that the Space Engineers Dedicated Server works independently.

The server should:

* Start successfully.
* Load the intended world.
* Accept player connections.
* Remain stable.
* Use valid server configuration.

Do not use the monitor to troubleshoot a fundamentally broken Space Engineers installation.

---

## Identify the Correct Server Instance

If multiple Space Engineers Dedicated Server instances exist on the machine, verify which instance the monitor should use.

Document:

* Instance name
* Relevant paths
* World/save location
* Configuration location
* Network configuration

This reduces the risk of monitoring the wrong instance.

---

## Verify Required Paths

If the monitor accesses Space Engineers files, ensure configured paths point to the correct locations.

Check for:

* Typographical errors
* Missing directories
* Permission problems
* Incorrect server instances
* Moved files

---

## File Permissions

The account running the monitor must have appropriate access to any required Space Engineers resources.

Avoid granting unnecessary full-system permissions.

---

## Network Configuration

Verify Space Engineers networking is already functioning.

Review:

* Windows Firewall
* Router/firewall rules
* Hosting-provider rules
* Space Engineers network settings
* Required ports

Do not expose additional ports solely because troubleshooting instructions suggest doing so unless they are actually required.

---

## Start Order

For initial testing, the recommended order is:

1. Start the Space Engineers Dedicated Server.
2. Wait for the world to load.
3. Verify the server is operational.
4. Start the TROA Discord SE Monitor.
5. Verify the monitor detects the intended server.
6. Verify Discord reporting.

---

## Multiple Servers

If your monitor version supports multiple Space Engineers instances, configure each server according to the documentation for that release.

Keep server names and paths clearly identifiable.

---

## Testing

After configuration:

1. Start Space Engineers.
2. Confirm the world loads.
3. Start the monitor.
4. Review startup output.
5. Check logs.
6. Verify Discord connectivity.
7. Verify server information is detected correctly.

---

## Monitor Cannot Detect the Server

Check:

* Space Engineers is running.
* The correct instance is configured.
* Required paths are valid.
* Permissions are correct.
* Network settings are correct.
* The installed monitor version supports the intended server configuration.

See [[Troubleshooting]].

---

**Previous:** [[Discord-Setup]]

**Next:** [[Updating]]
