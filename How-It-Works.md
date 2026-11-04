# ⚙️ How It Works

| Job | Tool used |
|---|---|
| List sessions, archived too | `mcp__ccd_session_mgmt__list_sessions` |
| Find the current session | `mcp__ccd_session_mgmt__get_session` with `self` |
| Archive / restore | `archive_session` / `unarchive_session` |
| Put a restored session back in its section | `mcp__ccd_sidebar__move_sessions` |
| Find Remote Control sessions | built-in `ListAgents` |
| Read the start of a loose session | `mcp__ccd_session_mgmt__list_events` |
| Suggest a name and a section | the mod's own model call (a small, fast Claude model) |
| Rename a session | `mcp__ccd_session_mgmt__set_session_title` |
| List and make sidebar sections | `mcp__ccd_sidebar__list_groups` / `create_group` |

- Your computer only. The one exception: when you press **Rename & sort**, the first few messages of each loose session go to Claude to suggest a name and a section. See [[Rename and Sort]].
- The pane remembers each session's section, even when the app forgets it after archiving.
- If auto mode's safety check hiccups, Apply retries once.
- The mod is a Claude Code mod (`hooks/register.tsx` draws the pane, `hooks/toggle.tsx` handles clicks).