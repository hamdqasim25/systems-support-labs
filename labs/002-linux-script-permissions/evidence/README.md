# Lab 002 screenshots

| Screenshot | Finding |
| --- | --- |
| [Failed direct launch](01-permission-denied.png) | Running `./scripts/report-errors.sh` returned `Permission denied`. |
| [Owner and original permissions](02-script-permissions.png) | `hamdi` owned the script. Mode `644` allowed Bash to read it and report both errors, but the owner lacked execute permission. |
| [Successful retest](03-verified-report.png) | After `chmod u+x`, mode `744` allowed the same user to launch the script directly. The errors on lines 2 and 4 matched the baseline. |

[Read the closed support ticket](../README.md) · [View the terminal transcript](../notes.md)
