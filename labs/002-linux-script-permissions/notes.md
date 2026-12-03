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

## Next check

Run the reporting script directly from the lab directory as `hamdi` and record the exact command and output before changing permissions.
