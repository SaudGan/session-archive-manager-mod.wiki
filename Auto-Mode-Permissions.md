# 🔐 Auto Mode Permissions

In auto mode, Claude Code's safety check refuses actions you did not ask for in the chat, and a button press does not count. To let **Apply** work, add these rules to `permissions.allow` in `~/.claude/settings.json`:

```json
"mcp__ccd_session_mgmt__archive_session",
"mcp__ccd_session_mgmt__unarchive_session",
"mcp__ccd_sidebar__move_sessions",
"mcp__ccd_sidebar__create_group",
"mcp__ccd_session_mgmt__set_session_title"
```

They allow archiving, restoring, renaming, and moving sessions into sidebar sections (new ones too). They **never** allow deleting.

The last two are only needed for [[Rename and Sort]].

Without them, use a mode that asks first and click **Allow** on each change.