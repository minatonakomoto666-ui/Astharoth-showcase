![Team Astaroth](team-astaroth.webp)

# Astharoth

## Defensive Anti-Ransomware Research & Recovery Validation

Developed by Minato Nakomoto

Astharoth is a defensive anti-ransomware research project focused on suspicious filesystem activity detection, conservative containment, backup integrity, and verified recovery.

The project prioritizes controlled response, evidence-based decisions, and data integrity.

## Detection Results

Results from controlled synthetic testing:

| Test | Result |
|---|---|
| Slow encryption detection | 396/500 (79.2%) |
| Burst detection | 500/500 (100%) |
| Legitimate activity flagged | 0/1000 (0%) |

Independent seed: `777001`

Legitimate profiles included:

- LEGIT
- BACKUP-LIKE

These results describe the tested synthetic datasets and should not be interpreted as real-world detection guarantees.

## Conservative Containment

Astharoth separates warnings from containment decisions.

Example: legitimate intensive filesystem activity.

| Evidence | Result |
|---|---|
| filesystem_pattern | 0.70 — strong |
| filesystem_slow_activity | 0.75 — weak |
| process_activity | No evidence |
| file_entropy | 0 hits |

Decision:

- `contain = False`
- `warn = True`

Validation criteria:

- Weak evidence alone does not trigger containment.
- Two strong independent evidence sources can authorize containment.
- Legitimate intensive activity can generate warnings without unnecessary containment.

## Backup & Recovery Integrity

Recovery validation:

- Backup creation completed successfully.
- Manifest persisted to disk.
- 30 files verified.
- Restoration completed successfully.
- Restored file hashes matched their original SHA-256 values.

## Robustness Validation

16 PASS / 0 FAIL

Tested scenarios:

- Corrupted JSON manifest rejected.
- Missing backup file detected.
- Modified file hash detected.
- Path traversal rejected.
- Existing restoration destination rejected safely.
- Suspension state survives database restart.
- Reused PID rejected through process creation-time validation.
- Backup directory remains outside the monitored directory.

## Real Sysmon Attribution Validation

Validated on Windows with real Sysmon (anti_ransomware_v32):

- 10 test files created in `C:\lab` from PowerShell.
- `sysmon_suspect(r'C:\lab')` returned `(15300, 'C:\\WINDOWS\\System32\\WindowsPowerShell\\v1.0\\powershell.exe', 10)`.
- Correct process attribution: the PID and executable that created the files, with all 10 files counted.
- Sysmon was uninstalled after the test.

This is a controlled local attribution test, not a real-ransomware efficacy claim.

## Architecture Principles

Astharoth emphasizes:

- Evidence-based detection.
- Conservative containment.
- Verified backup integrity.
- Safe restoration behavior.
- Persistent state validation.
- Controlled and authorized testing.

## Limitations

Astharoth is a research project, not a certified commercial endpoint protection product.

Current results come from controlled testing. They do not establish guaranteed protection against unknown ransomware or prove superiority over commercial security products.

Independent real-world validation remains necessary.

## Project Status

Research and validation project — active development.

The detection and recovery engine remains private.

Testing is intended for authorized environments only.

---

Astharoth — Minato Nakomoto
