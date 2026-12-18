# notify-when

Watches a condition in the background,
and sends a GNOME desktop notification when the condition becomes true or fails.

1. **Desktop**: the agent checks for `notify-send` and a D-Bus session bus.
2. **Check**: the agent writes a read-only shell command that prints `success`, `failure`, or `pending`.
   It uses a skill that already knows the condition when one exists, for example `check-deploy`.
3. **Watch**: the agent runs a polling loop as a background task.
   The loop sends the notification itself.
4. **Report**: when the loop stops, the agent gives you the result in the chat.

The loop sends one notification for each end state:

| End state | Notification |
| --- | --- |
| The condition is true | ✅ normal |
| The condition can no longer become true | ❌ critical |
| The check fails 5 times in a row | ⚠️ critical |
| The deadline passes (4 hours by default) | ⏱ critical |

```mermaid
flowchart TD
    A[Check notify-send and D-Bus] --> B[Write a read-only check]
    B --> C[Start the loop as a background task]
    C --> D{State?}
    D -- pending --> E{Deadline or 5 errors?}
    E -- no --> D
    E -- yes --> F[Critical notification]
    D -- success --> G[Normal notification]
    D -- failure --> F
    F --> R[Report in the chat]
    G --> R
```

## Usage

```text
/notify-when 09e1a306e25 is live on staging
/notify-when PR 123 merges
/notify-when the build in build.log finishes
```

## Requirements

- A local GNOME desktop, or another desktop with a notification daemon, and `notify-send`.
  The skill does not work in a remote session such as `cg work` or `chainctl develop`.
- An open Claude Code session.
  The background task stops when the session closes.
