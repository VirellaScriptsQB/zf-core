=====================================
        zf-core | README.txt
=====================================

zf-core is the base dependency for all zf scripts.
It provides a centralized permission system, logging,
and shared safety limits used across the framework.

This resource DOES NOT provide gameplay features by itself.
It must be started before any other zf-* resources.

-------------------------------------
REQUIREMENTS
-------------------------------------
- FXServer (latest recommended)
- Lua 5.4 enabled
- QBX / QBCore compatible environment
- qbx_logger (for logging support)

-------------------------------------
INSTALLATION
-------------------------------------
1. Place `zf-core` inside your server's resources folder
2. Ensure it is started BEFORE any zf scripts

Example server.cfg:
ensure zf-core
ensure zf-adminmenu
ensure zf-whatever

-------------------------------------
PERMISSIONS SYSTEM
-------------------------------------
zf-core supports three permission modes that apply
to ALL zf scripts.

Configuration:

Config.Permissions = {
    mode = 'ace',
    ace = 'zf.core',
    allow = {}
}

MODES:
- ace
  Uses FiveM ACE permissions only

- license
  Uses a hardcoded license allowlist only

- both
  Either ACE permission OR license allowlist will grant access

ACE PERMISSION:
By default, the permission checked is:
    zf.core

Example server.cfg:
add_ace group.admin zf.core allow
add_principal identifier.license:xxxxxxxxxxxxxxxxxxxxxxxx group.admin

LICENSE ALLOWLIST:
Only used if mode is 'license' or 'both'

Example:
Config.Permissions.allow = {
    ['license:3231a41fec11bf0d4955e2eae9652e7421d1bf2b'] = true,
}

-------------------------------------
RUNTIME ACE OPTIONS
-------------------------------------
Config.RuntimeAce = false
Config.AdminPrincipal = 'group.admin'

RuntimeAce:
- If false: ACE permissions must be defined in server.cfg
- If true: zf-core can grant ACE permissions at runtime
  (NOT persistent, resets on restart)

AdminPrincipal:
- Default admin principal group used for permission checks

-------------------------------------
LOGGING SYSTEM
-------------------------------------
zf-core uses the qbx logger module.
Logs can be sent to console and optionally to Discord.

Configuration:

Config.Logging = {
    enabled = true,
    webhook = nil,
    tags = { '@everyone' },
    color = 'green'
}

OPTIONS:
- enabled
  Enables or disables logging entirely

- webhook
  Discord webhook URL (leave nil to disable Discord logging)

- tags
  Optional Discord mentions (roles or users)

- color
  Embed color used in Discord logs

-------------------------------------
SAFETY LIMITS
-------------------------------------
These limits prevent abuse, crashes, and malformed data.

Config.MaxReasonLen = 200
Config.MaxCoordAbs = 100000.0

MaxReasonLen:
- Maximum length for text reasons (bans, kicks, logs, etc.)

MaxCoordAbs:
- Absolute coordinate limit to prevent invalid teleports
  or world-breaking values

-------------------------------------
NOTES
-------------------------------------
- zf-core must always be running for zf scripts to work
- Misconfigured permissions will cause features to fail silently
- Runtime ACE is intended for development, not production
- Restart required after changing server.cfg permissions

-------------------------------------
SUPPORT
-------------------------------------
Use the official zf support channel or repository
for bug reports and updates.

=====================================
          END OF FILE
=====================================
