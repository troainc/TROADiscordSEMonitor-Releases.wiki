All notable changes to **TROADiscordSEMonitor** are documented here.

TROADiscordSEMonitor is a **Torch plugin for Space Engineers** designed to provide Discord integration, server monitoring, administrative functionality, dashboards, webhook support, and remote server-management capabilities.

> **Note:** Earlier development work was not consistently assigned formal public version numbers. Historical changes below are therefore organized by development stage until official release versions are established.

---

# Unreleased

## Security Hardening

### Changed

* Changed the default Discord-to-Torch command security model.
* `AllowAnyTorchCommand` now defaults to:

```text
false
```

* Introduced a safer default command allowlist.
* Initial permitted administrative commands include:

```text
save
restart
stop
start
```

* Administrators must explicitly enable unrestricted Torch command execution if they choose to use it.
* Reduced the possibility of accidental exposure of unrestricted Torch administrative commands through Discord.

### Security

* Began dedicated security-hardening work for Discord command execution.
* Created security-focused development/testing work before merging changes into the main release branch.
* Improved the principle-of-least-privilege approach for remote administration.
* Restricted Discord command execution by default instead of allowing arbitrary Torch commands.

---

# Discord Command Integration

## Added

* Added Discord-to-Torch command functionality.
* Added the ability for authorized Discord users to execute supported Torch administrative commands.
* Added command authorization controls.
* Added configurable command allowlisting.
* Added support for restricting which Torch commands may be executed through Discord.
* Added Discord user authorization validation before administrative command execution.

## Administration

The Discord integration supports administrative workflows such as:

```text
save
restart
stop
start
```

Additional Torch commands may be permitted depending on administrator configuration.

---

# Discord Administrator Mapping

## Added

* Added Discord identity-to-Steam ID administrator mapping.
* Added support for associating authorized Discord users with Space Engineers/Steam administrative identities.
* Added authorization handling intended to prevent unauthorized Discord users from executing protected server commands.
* Added administrative identity validation as part of Discord command processing.

## Security

Administrative access should only be assigned to trusted Discord accounts.

Server operators should periodically review configured Discord administrators and remove accounts that no longer require access.

---

# Discord Gateway Integration

## Added

* Added direct Discord Gateway connectivity.
* Added Discord WebSocket communication.
* Added Discord Gateway authentication and session handling.
* Added processing of Discord Gateway events.
* Added Discord message/event handling required for interactive Discord functionality.

## Technical

The plugin implements Discord connectivity while maintaining compatibility with the project's **.NET Framework 4.8 / C# 5** environment.

This required implementation of lower-level networking functionality rather than depending entirely on modern Discord SDKs.

---

# Discord REST Integration

## Added

* Added Discord REST API communication.
* Added HTTP-based Discord communication for supported plugin operations.
* Added Discord API request handling using framework-compatible networking components.
* Added functionality supporting communication between Torch, Space Engineers, and Discord.

---

# WebSocket Networking

## Added

* Added TLS socket handling.
* Added WebSocket upgrade support.
* Added WebSocket frame processing.
* Added Discord Gateway WebSocket communication.
* Added lower-level networking functionality required for Discord Gateway compatibility.

## Technical

The implementation was designed around the limitations and compatibility requirements of:

```text
.NET Framework 4.8
C# 5
Torch
Space Engineers Dedicated Server
```

---

# Space Engineers Monitoring

## Added

* Added Space Engineers Dedicated Server monitoring functionality.
* Added integration between the running Torch environment and Discord.
* Added server-status monitoring capabilities.
* Added infrastructure for reporting Space Engineers server information externally.
* Added monitoring functionality designed for server administrators and gaming communities.

---

# Discord Dashboard

## Added

* Added Discord dashboard functionality.
* Added the ability to present Space Engineers server information through Discord.
* Added infrastructure for keeping Discord communities informed about server status.
* Added dashboard-oriented server monitoring output.

## Improved

* Centralized server information into Discord rather than requiring administrators or players to directly access the game server for basic monitoring information.

---

# Webhook Integration

## Added

* Added webhook functionality.
* Added support for sending server-related information through configured webhook integrations.
* Added infrastructure for external notifications and server-status communication.
* Added additional options for connecting Space Engineers monitoring information with external services.

---

# Vote API Integration

## Added

* Added vote API functionality.
* Added infrastructure for communicating with supported voting services.
* Added functionality allowing voting information to be incorporated into the server-monitoring ecosystem.
* Added external API communication required for vote-related features.

---

# Torch Integration

## Added

* Developed TROADiscordSEMonitor as a native **Torch plugin**.
* Added integration with the Torch server-management environment.
* Added access to supported Torch administrative functionality.
* Added Discord-based administrative workflows around Torch.
* Added server-management functionality without requiring administrators to remain connected directly to the server console.

---

# Framework Compatibility

## Technical

TROADiscordSEMonitor targets:

```text
.NET Framework 4.8
C# 5
Torch
Space Engineers Dedicated Server
```

Development has been designed around compatibility with the Torch and Space Engineers runtime environment.

### Added

* Framework-compatible HTTP communication.
* TLS networking support.
* WebSocket communication.
* Discord Gateway connectivity.
* Discord REST communication.
* Torch integration without requiring a modern .NET runtime migration.

---

# Security Model

## Added

The plugin's administrative security model includes multiple layers:

### Discord Authorization

Discord users must be authorized before protected administrative functionality can be accessed.

### Steam Administrator Mapping

Discord identities can be associated with appropriate Steam administrative identities.

### Command Allowlisting

Administrators can control which Torch commands are permitted through Discord.

### Restricted Defaults

Unrestricted Torch command execution is disabled by default in the security-hardened configuration.

---

# Documentation

## Added

Created the initial GitHub Wiki documentation structure.

Documentation now includes:

* [[Home]]
* [[Installation]]
* [[System-Requirements]]
* [[Configuration]]
* [[Discord-Setup]]
* [[Space-Engineers-Setup]]
* [[Updating]]
* [[Troubleshooting]]
* [[FAQ]]
* [[Release-Notes]]
* [[Changelog]]

## Improved

* Added installation guidance.
* Added configuration guidance.
* Added Discord setup documentation.
* Added Space Engineers setup documentation.
* Added upgrade procedures.
* Added troubleshooting guidance.
* Added security recommendations.
* Added credential-protection warnings.
* Added administrator-focused documentation.

---

# Security Recommendations

TROADiscordSEMonitor administrators should never publicly expose:

```text
Discord Bot Tokens
API Keys
Passwords
Authentication Tokens
Webhook Secrets
Private Server Credentials
Sensitive Configuration Files
```

Discord bot tokens and other credentials should never be committed to the GitHub repository.

If a credential is exposed, it should be revoked or rotated immediately.

---

# Planned / In Development

Future releases may continue improving:

* Discord command security
* Administrator authorization
* Command allowlisting
* Server monitoring
* Discord dashboard functionality
* Logging
* Error handling
* Gateway reliability
* WebSocket reliability
* Configuration validation
* Documentation
* Installation experience
* Upgrade procedures
* API integrations

Features listed in this section should not be considered released until they appear under an official release entry.

---

# Versioning Going Forward

Future public releases should use a consistent version format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

### MAJOR

Major architectural changes or changes that may break compatibility.

### MINOR

New features that maintain compatibility with the existing release.

### PATCH

Bug fixes, security fixes, and smaller improvements.

---

# Changelog Categories

Future releases should use the following categories where applicable:

```text
Added
Changed
Improved
Fixed
Security
Deprecated
Removed
Known Issues
```

---

# Project

**TROADiscordSEMonitor**

Torch + Space Engineers + Discord monitoring and administration.

Built to provide server operators with better visibility, Discord integration, monitoring, and controlled remote administration of their Space Engineers environments.

---

**Documentation:** [[Home]]

**Installation:** [[Installation]]

**Updating:** [[Updating]]

**Release Information:** [[Release-Notes]]
