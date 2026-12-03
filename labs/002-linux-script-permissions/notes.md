# Lab 002 investigation notes

## Initial setup

I created the lab directories under my WSL home directory and confirmed the working path before creating the sample log.

```bash
mkdir -p ~/systems-support-labs/labs/002-linux-script-permissions/{samples,scripts,evidence}
cd ~/systems-support-labs/labs/002-linux-script-permissions
pwd
```

```text
/home/hamdi/systems-support-labs/labs/002-linux-script-permissions
```

I created a five-line sample log with three informational entries and two errors.

```bash
cat > samples/support.log <<'EOF'
INFO Support portal started
ERROR Ticket export failed
INFO User signed in
ERROR Report file missing
INFO Support portal stopped
EOF
```

## Expected report output

I ran the following check as `hamdi`. The pattern matches lines starting with `ERROR`, and `-n` prints their original line numbers.

```bash
grep -n '^ERROR' samples/support.log
```

```text
2:ERROR Ticket export failed
4:ERROR Report file missing
```

This confirms my account could read the sample log and establishes the two entries I expect the reporting script to return.

## Reproducing the fault

From the lab directory, I created the reporting script and tested both ways of launching it.

```console
$ cat > scripts/report-errors.sh <<'EOF'
#!/usr/bin/env bash
grep -n '^ERROR' samples/support.log
EOF
$ ./scripts/report-errors.sh
bash: ./scripts/report-errors.sh: Permission denied
$ whoami
hamdi
$ ls -l scripts/report-errors.sh
-rw-r--r-- 1 hamdi hamdi 57 Dec  3 22:07 scripts/report-errors.sh
$ bash scripts/report-errors.sh
2:ERROR Ticket export failed
4:ERROR Report file missing
```

My account owned the script and could read it. The owner permissions were `rw-`, so the execute bit was missing. Passing the script to Bash produced the expected report.

## Next check

Add execute permission for the owner, then repeat the direct launch as `hamdi` and compare its output with the baseline.
