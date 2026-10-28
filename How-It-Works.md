# ⚙️ How It Works

| Job | Tool used |
|---|---|
| List sessions, archived too | `mcp__ccd_session_mgmt__list_sessions` |
| Find the current session | `mcp__ccd_session_mgmt__get_session` with `self` |
| Archive / restore | `archive_session` / `unarchive_session` |
| Put a restored session back in its section | `mcp__ccd_sidebar__move_sessions` |
| Find Remote Control sessions | built-in `ListAgents` |

- Your computer only. Nothing is sent anywhere else.
- The pane remembers each session's section, even when the app forgets it after archiving.
- If auto mode's safety check hiccups, Apply retries once.
- The mod is a Claude Code mod (`hooks/register.tsx` draws the pane, `hooks/toggle.tsx` handles clicks).