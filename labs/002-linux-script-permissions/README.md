# 002 · Investigate a Linux script permissions fault

**Status** · In progress

**Scenario** · A user tries to run a Bash script that reports errors from a sample log. The shell displays `Permission denied`. The user needs to run the report from their usual account.

**Environment** · WSL, Bash, local account `hamdi`

## Investigation

I checked the sample log directly to establish what the report should return.

| Check and reason | Actual observation | Next action |
| --- | --- | --- |
| Read `samples/support.log` with `grep -n '^ERROR'` as `hamdi`. | Line 2 contained `Ticket export failed` and line 4 contained `Report file missing`. Both entries began with `ERROR`. | Run the reporting script as the same user and compare its output with these two entries. |
| Launch `./scripts/report-errors.sh` from the lab directory. | Bash reported `Permission denied`. | Inspect ownership and permissions. |
| Check `whoami` and `ls -l scripts/report-errors.sh`. | I was signed in as `hamdi`, the file owner. The mode was `-rw-r--r--` (644). | Test whether Bash can read the script and generate the report. |
| Run `bash scripts/report-errors.sh`. | The report returned the expected errors on lines 2 and 4. | Grant owner execute permission and repeat the direct launch. |

## Resolution and verification

- **Cause** · The script lacked execute permission. Its owner could read it through Bash, but direct execution failed.
- **Change** · [Record the command, why you chose it and how to reverse it.]
- **Retest** · [As the original user, repeat the original command and compare the report with the sample log.]

## Evidence

[Baseline terminal output](notes.md#expected-report-output) shows the two matching entries and their line numbers.

[Pre-fix terminal output](notes.md#reproducing-the-fault) records both launch methods and the original permissions.

## Ticket closure

[Write a short update for the user once you have verified the report works. Record any outstanding issue.]
