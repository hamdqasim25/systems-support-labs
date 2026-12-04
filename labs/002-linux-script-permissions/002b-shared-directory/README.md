# Lab 002B · Restore read-only access to a shared report

**Status** · Planned  
**Environment** · Bash in WSL, with sudo available for setup  
**Ticket** · A support analyst can see a handover report listed in a shared directory but gets `Permission denied` when opening it. The analyst needs to read the report. Only its owner should be able to edit or replace it. An unrelated account should have no access.

## 1. Set up the ticket

Run these commands in one WSL terminal as your usual user. Keep that terminal open so the variables stay available. Use the Linux filesystem under `/tmp`. This creates a fresh practice directory each time. Your primary group stands in for the support team, and the existing `nobody` account represents an unrelated user.

```bash
id
id nobody
team=$(id -gn)
labdir=$(mktemp -d /tmp/lab002b.XXXXXXXX)
printf 'Practice directory: %s\n' "$labdir"
printf '%s\n' 'Handover: ticket export needs review.' > "$labdir/handover.txt"
sudo chown root:"$team" "$labdir/handover.txt" "$labdir"
sudo chmod 600 "$labdir/handover.txt"
sudo chmod 740 "$labdir"
```

Check that your account is a member of the chosen group and that `nobody` is outside it. Run the analyst's checks as your usual user.

## 2. Reproduce and investigate

```bash
ls -1 --color=never "$labdir"
cat "$labdir/handover.txt"
ls -ld "$labdir"
namei -l "$labdir/handover.txt"
```

Record which command can see the filename and which can open it. Compare your `id` output with the directory owner and group. What does the group's `r--` allow on a directory? Where does the path walk stop? If `namei` is unavailable, use `ls -ld "$labdir"` and `ls -l "$labdir/handover.txt"` to inspect the two levels.

## 3. Isolate each fault

Make a prediction before each change. Repeat the same `cat` after each one so you can identify the effect of each permission.

<details>
<summary>Show the repair steps</summary>

First grant the group search (traverse) permission on the directory. Then inspect the file as the analyst.

```bash
sudo chmod g+x "$labdir"
ls -l "$labdir/handover.txt"
cat "$labdir/handover.txt"
```

The directory should now allow lookup by name. If the read still fails, inspect which permissions apply to you on the file itself. Grant the group read permission on the report.

```bash
sudo chmod g+r "$labdir/handover.txt"
cat "$labdir/handover.txt"
```

</details>

## 4. Verify the access requirements

```bash
id -un
stat -c '%A %a %U:%G %n' "$labdir" "$labdir/handover.txt"
cat "$labdir/handover.txt"
test -w "$labdir/handover.txt"; echo "Analyst file write check: $?"
test -w "$labdir"; echo "Analyst directory write check: $?"
sudo -u nobody -- id
sudo -u nobody -- cat "$labdir/handover.txt"
```

Close the ticket when the analyst reads the handover, both write checks return `1` (false), and the outsider's read returns `Permission denied`. Checking directory write access matters because replacing a file involves modifying its directory entry. Expected final modes are `750` on the directory and `640` on the report.

## Notes and evidence

Record your actual observations in [the investigation notes](notes.md). Capture the initial failure, the read that still fails after the first repair, and the final access checks. Use those results to explain why both changes were necessary.

[Back to Lab 002](../README.md)
