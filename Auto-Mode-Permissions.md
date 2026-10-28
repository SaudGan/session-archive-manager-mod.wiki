# 🔐 Auto Mode Permissions

In auto mode, Claude Code's safety check refuses actions you did not ask for in the chat, and a button press does not count. To let **Apply** work, add these three rules to `permissions.allow` in `~/.claude/settings.json`:

```json
"mcp__ccd_session_mgmt__archive_session",
"mcp__ccd_session_mgmt__unarchive_session",
"mcp__ccd_sidebar__move_sessions"
```

They allow archiving, restoring and moving sessions. They **never** allow deleting.

Without them, use a mode that asks first and click **Allow** on each change.