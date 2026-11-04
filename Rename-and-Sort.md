# ✨ Rename & Sort

The **Rename & sort** button tidies sessions that sit in no section. Claude suggests a clearer name and the best section for each one. **Nothing changes until you press Apply.**

## How to use it

1. Type **`/sessions`**.
2. Press **Rename & sort**, next to Refresh. A line under the buttons shows its progress.
3. Open **This Computer**. Each session with a suggestion shows:
   - **New name:** the name Claude suggests
   - **Move to:** the section, marked **(new section)** if it does not exist yet
   - **Skip:** throws that suggestion away
4. Press **Skip** on any you do not want.
5. Press **Apply**. The count in **Apply (n)** includes the suggestions that are waiting.

## Which sessions it works on

| Touched | Never touched |
|---|---|
| Shown sessions in **This Computer** (no section yet) | Sessions already in a section |
| | Archived sessions |
| | Pinned sessions, such as your main session |
| | The session you are in |
| | Sessions started by another session (they move with their parent) |
| | Remote Control sessions on claude.ai |

## What it sends

Only when you press the button, the mod sends the first few messages of each loose session to Claude, the same service you already use, so it can suggest a name and a section. Nothing else leaves your computer.

## Good to know

- New sections are made only when you press **Apply**, and only for suggestions you did not skip.
- Press **Refresh** and any suggestion whose session is no longer loose goes away.
- In auto mode, Apply needs two more rules. See [[Auto Mode Permissions]].
- If a rename or move is refused, the pane shows one short line with the session name and the reason. See [[Troubleshooting]].
