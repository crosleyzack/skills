---
name: notify-when
description: "Watch a condition in the background and send a GNOME desktop notification when it becomes true or fails. Use when the user runs /notify-when, or asks to be notified, pinged, or alerted when something happens, such as a deploy, a CI run, a PR merge, or a long command."
argument-hint: "<condition>"
---

Input: `$ARGUMENTS`: the condition in text, for example `09e1a306e25 is live on staging` or `PR 123 merges`.

Do the steps in order.
If you cannot make a step Done, stop and tell the user the cause.

## 1. Check the desktop

Run `command -v notify-send` and `echo "$DBUS_SESSION_BUS_ADDRESS"`.

Done when `notify-send` exists and the bus address is not empty.
If one is missing, the session is not on a local desktop, for example a remote workstation.
Stop and tell the user.

## 2. Write the check

Write a **check**: a read-only shell command that prints one word, `success`, `failure`, or `pending`.

- `success`: the condition is true.
- `failure`: the condition can no longer become true, for example a failed deploy, a failed CI run, or a closed PR.
  Find each terminal failure state.
  A check that knows only `success` stays silent on a failure, and silence looks the same as `pending`.
- `pending`: anything else.

If a skill already knows how to check the condition, read it and use its commands.
For example, `check-deploy` knows how to find the deploy status of a commit.

The check must not change state.
Do not deploy, merge, rerun, or write.

Choose these values:

- **Interval**: 30 seconds or more for a remote API, 1 second for a local file or process.
- **Deadline**: 4 hours, unless the user gives a different time.
- **Title** and **body**: the text of the notification, for example `Deployed` and `09e1a306e25 is live on chainops.dev`.

Run the check one time.
Done when it prints one of the three words.

## 3. Start the watch

Tell the user the check, the interval, and the deadline in three lines.
Do not wait for approval.

Run this script with the Bash tool and `run_in_background: true`.
Replace each `<...>` value.

```bash
check() { <check>; }
deadline=$(( $(date +%s) + <deadline seconds> ))
errors=0
while :; do
  if state=$(check 2>/dev/null); then errors=0; else state=error; errors=$((errors + 1)); fi
  case "$state" in
    success) notify-send -a Claude "✅ <title>" "<body>"; echo success; exit 0 ;;
    failure) notify-send -a Claude -u critical "❌ <title>" "Failed: <body>"; echo failure; exit 1 ;;
  esac
  if (( errors >= 5 )); then
    notify-send -a Claude -u critical "⚠️ <title>" "The check failed 5 times in a row"; echo error; exit 3
  fi
  if (( $(date +%s) > deadline )); then
    notify-send -a Claude -u critical "⏱ <title>" "No result before the deadline"; echo timeout; exit 2
  fi
  sleep <interval seconds>
done
```

The script sends the notification itself, so it arrives when you are busy or wait for the user.
Do not use the Monitor tool, because a monitor stops after 30 minutes.

Done when the background task runs.
Tell the user its task ID, and that it stops if they close the session.

## 4. Report the result

When the background task finishes, give the user the result and its exit code in one line.
Do not send a second notification.
Do not act on the result, unless the user asked you to.
