# 002 · Investigate a Linux script permissions fault

**Status** · In progress

**Scenario** · A user tries to run a Bash script that reports errors from a sample log. The shell displays `Permission denied`. The user needs to run the report from their usual account.

**Environment** · WSL, Bash, local account `hamdi`

## Investigation

I checked the sample log directly to establish what the report should return.

| Check and reason | Actual observation | Next action |
| --- | --- | --- |
| Read `samples/support.log` with `grep -n '^ERROR'` as `hamdi`. | Line 2 contained `Ticket export failed` and line 4 contained `Report file missing`. Both entries began with `ERROR`. | Run the reporting script as the same user and compare its output with these two entries. |
| Repeat the user's command from the same working directory. | | |
| Check the test user's identity, the script owner and its permissions. | | |
| Compare the evidence with the permissions needed to run the script. | | |

## Resolution and verification

- **Cause** · [Which observation explains the error?]
- **Change** · [Record the command, why you chose it and how to reverse it.]
- **Retest** · [As the original user, repeat the original command and compare the report with the sample log.]

## Evidence

[Baseline terminal output](notes.md#expected-report-output) shows the two matching entries and their line numbers.

## Ticket closure

[Write a short update for the user once you have verified the report works. Record any outstanding issue.]
