Common questions about the **TROA Discord SE Monitor**.

---

## What is the TROA Discord SE Monitor?

The TROA Discord SE Monitor is designed to help integrate monitoring of a **Space Engineers Dedicated Server** with Discord and associated server-management workflows.

---

## Do I need a Space Engineers Dedicated Server?

The monitor is intended for Space Engineers server environments.

Review [[Space-Engineers-Setup]] for configuration information.

---

## Do I need a Discord bot?

Discord-integrated functionality may require a Discord application and bot.

See [[Discord-Setup]].

---

## Where do I get the latest version?

Use the official GitHub Releases section for the TROA Discord SE Monitor Releases project.

Avoid unofficial mirrors.

---

## Can I update without backing up?

It is strongly recommended that you create a backup first.

See [[Updating]].

---

## Should I share my Discord bot token when asking for support?

**No.**

Never provide your Discord bot token in a public issue, Discord message, screenshot, or log.

Support personnel should not need your raw bot token to diagnose ordinary problems.

---

## What if my bot token was exposed?

Regenerate the token through Discord and update your monitor configuration with the replacement.

Treat the old token as compromised.

---

## Why is my bot offline?

Common causes include:

* Invalid token
* Incorrect configuration
* Network connectivity problems
* Discord connectivity problems
* Application startup failure

See [[Troubleshooting]].

---

## Why isn't the bot posting?

Check:

* Channel ID
* Bot permissions
* Category permissions
* Monitor configuration
* Logs

---

## Why can't the monitor detect Space Engineers?

Confirm the dedicated server works without the monitor.

Then verify:

* Correct server instance
* Correct paths
* Permissions
* Configuration
* Monitor version

See [[Space-Engineers-Setup]].

---

## Where are errors recorded?

Check the application's available logging or console output.

Logging behavior can vary between releases.

---

## Can I run multiple Space Engineers servers?

Support for multiple instances depends on the capabilities of the installed monitor release.

Check [[Release-Notes]] for your version.

---

## How do I report a bug?

Before reporting a bug:

1. Reproduce the problem.
2. Check [[Troubleshooting]].
3. Check [[FAQ]].
4. Review [[Release-Notes]].
5. Collect relevant logs.
6. Remove sensitive information.
7. Document the steps needed to reproduce the problem.

---

## What information should I provide?

Useful information includes:

```text
Monitor Version:
Operating System:
Space Engineers Environment:
Problem:
Expected Behavior:
Actual Behavior:
Steps to Reproduce:
Relevant Logs:
```

Never include passwords or authentication tokens.

---

## Where should I start?

For a new installation:

[[Installation]]

For configuration:

[[Configuration]]

For Discord:

[[Discord-Setup]]

For Space Engineers:

[[Space-Engineers-Setup]]

For problems:

[[Troubleshooting]]

---

**Previous:** [[Troubleshooting]]

**Next:** [[Release-Notes]]
