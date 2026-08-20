This guide covers safely updating the **TROA Discord SE Monitor**.

---

## Before Updating

Never perform a production update without first protecting your current configuration.

Before installing a new release:

1. Review [[Release-Notes]].
2. Stop the monitor.
3. Back up configuration.
4. Back up the current installation.
5. Document the currently installed version.

---

## Create a Backup

Example backup structure:

```text
C:\TROA\Backups\SEMonitor\
```

Consider creating version-specific backups:

```text
C:\TROA\Backups\SEMonitor\Previous-Version\
```

Preserve configuration and any other files required to restore the previous installation.

---

## Stop the Monitor

Ensure the existing monitor process is completely stopped before replacing application files.

Verify that no monitor process remains active.

---

## Download the New Release

Download the desired release from the project's official GitHub Releases section.

Review its release notes before installation.

---

## Install the Update

Follow the instructions provided with the specific release.

Do not assume configuration files can always be replaced without review.

A newer release may:

* Introduce new settings.
* Remove obsolete settings.
* Change configuration formats.
* Add dependencies.
* Change monitoring behavior.

---

## Preserve Configuration

Do not blindly overwrite your known-good configuration.

Compare configuration requirements between the old and new versions.

Add new settings where required.

---

## Start the Updated Monitor

After installation:

1. Start the monitor.
2. Observe startup output.
3. Check logs.
4. Verify Discord connectivity.
5. Verify Space Engineers connectivity.
6. Confirm expected monitoring behavior.

---

## Rollback

If a release causes significant problems:

1. Stop the monitor.
2. Preserve logs from the failed version.
3. Restore the previous application backup.
4. Restore compatible configuration.
5. Start the previous version.
6. Verify operation.

Report reproducible problems through the project's support process.

---

## After Updating

Verify:

* Monitor starts normally.
* Discord bot connects.
* Expected channels work.
* Space Engineers server is detected.
* Monitoring functions work.
* No recurring critical errors appear.

---

**Previous:** [[Space-Engineers-Setup]]

**Next:** [[Troubleshooting]]
