# 002 · Investigate a Linux script permissions fault

**Status** · In progress

**Scenario** · A user tries to run a Bash script that reports errors from a sample log. The shell displays `Permission denied`. The user needs to run the report from their usual account.

**Environment** · [Linux distribution, WSL or VM, shell and test account]

## Investigation

Keep a running [command log](notes.md). Summarise the checks that influenced your diagnosis here.

| Check and reason | Actual observation | Next action |
| --- | --- | --- |
| Repeat the user's command from the same working directory. | | |
| Check the test user's identity, the script owner and its permissions. | | |
| Compare the evidence with the permissions needed to run the script. | | |

## Resolution and verification

- **Cause** · [Which observation explains the error?]
- **Change** · [Record the command, why you chose it and how to reverse it.]
- **Retest** · [As the original user, repeat the original command and compare the report with the sample log.]

## Evidence

Upload screenshots to the [evidence folder](evidence/) and link each one here with a caption explaining what it proves.

## Ticket closure

[Write a short update for the user once you have verified the report works. Record any outstanding issue.]
