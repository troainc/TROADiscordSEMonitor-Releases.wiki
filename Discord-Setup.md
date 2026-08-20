This guide covers the general Discord configuration required for the **TROA Discord SE Monitor**.

---

## Overview

The monitor can integrate with Discord to provide Space Engineers monitoring information and other supported functionality.

A Discord application and bot may be required depending on the release.

---

## 1. Create or Select a Discord Application

Use the Discord Developer Portal to create or select the application that will be used by the monitor.

Keep the application dedicated to its intended purpose whenever practical.

---

## 2. Configure the Bot

Configure the bot associated with the application.

Depending on the monitor version, additional Discord functionality or permissions may be required.

Only enable permissions the bot actually needs.

---

## 3. Obtain the Bot Token

The bot token authenticates the monitor with Discord.

Treat this token exactly like a password.

### Never Share Your Token

Do not:

* Post it in Discord.
* Upload screenshots containing it.
* Commit it to GitHub.
* Send it through public support channels.
* Include it in public bug reports.

If the token is exposed, regenerate it.

---

## 4. Invite the Bot

Invite the bot to the Discord server where the monitor will operate.

Grant only the permissions necessary for the supported monitor functionality.

Depending on functionality, this could include access to:

* View channels
* Send messages
* Read message history
* Embed links

Additional permissions may be required by specific features.

---

## 5. Enable Developer Mode

Discord Developer Mode makes it easier to obtain IDs required by applications.

After enabling Developer Mode, you can copy identifiers for resources such as:

* Servers
* Channels
* Users

---

## 6. Obtain the Guild / Server ID

Copy the ID of the Discord server where the monitor will operate.

Enter that value in the appropriate monitor configuration setting when required.

---

## 7. Obtain Channel IDs

Copy the ID for each Discord channel used by the monitor.

Make sure the bot can:

* See the channel.
* Send messages where required.
* Access any additional functionality required by your monitor version.

---

## 8. Configure the Monitor

Enter the required Discord information into the monitor configuration.

Depending on version, this may include:

```text
Bot Token
Guild / Server ID
Channel ID
```

Never use example values from documentation as production credentials.

---

## 9. Start the Monitor

Start the application and verify that Discord authentication succeeds.

Check application logs if the bot does not connect.

---

## Bot Appears Offline

Verify:

* The token is correct.
* The token has not been regenerated.
* The bot was invited to the correct server.
* Internet connectivity is available.
* Discord is reachable from the server.
* Required application configuration is valid.

---

## Bot Cannot Send Messages

Verify:

* The Channel ID is correct.
* The bot can view the channel.
* The bot has permission to send messages.
* Discord category permissions are not overriding channel permissions.

---

## Security

Use the principle of least privilege.

Do not give the monitor or its Discord bot Administrator permissions unless a verified feature specifically requires them.

---

**Previous:** [[Configuration]]

**Next:** [[Space-Engineers-Setup]]
