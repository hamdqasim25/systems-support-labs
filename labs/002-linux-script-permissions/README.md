# 002 · Investigate a Linux script permissions fault

**Status** · Completed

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
- **Change** · I ran `chmod u+x scripts/report-errors.sh` to grant execute permission to the owner only. To reverse this change, use `chmod u-x scripts/report-errors.sh`.
- **Retest** · As `hamdi`, I ran `./scripts/report-errors.sh` again. It printed the expected errors from lines 2 and 4.

## Evidence

| Screenshot | Finding |
| --- | --- |
| [Failed direct launch](evidence/01-permission-denied.png) | Running `./scripts/report-errors.sh` returned `Permission denied`. |
| [Owner and original permissions](evidence/02-script-permissions.png) | `hamdi` owned the script. Mode `644` allowed Bash to read it and report both errors, but the owner lacked execute permission. |
| [Successful retest](evidence/03-verified-report.png) | After `chmod u+x`, mode `744` allowed the same user to launch the script directly. The errors on lines 2 and 4 matched the baseline. |

The [investigation notes](notes.md) include the sample log, baseline output and complete retest.

## Ticket closure

Closed. You can now run `./scripts/report-errors.sh` from the lab directory using your usual account. The report lists both errors in the sample log.

## Follow-up exercise

[Lab 002B · Restore read-only access to a shared report](002b-shared-directory/README.md) · Planned. Diagnose two permission faults along one path and test the result as both a support user and an unrelated account.
