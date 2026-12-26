# Astharoth

Defensive anti-ransomware research by Minato Nakomoto.

## Detection
- Slow encryption: 396/500 (independent seed 777001)
- Burst: 500/500
- Legitimate profiles: 0/1000 flagged (legit + backup-like)

## Containment
- filesystem_pattern[strong]=0.70, filesystem_slow_activity[weak]=0.75
- contain=False, warn=True on legitimate text
- Weak signal alone does not contain; two strong sources do

## Restore / Robustness: 16 PASS, 0 FAIL
- backup() no exception, manifest on disk
- verify_backup (30 files), restore_backup, identical hashes
- Corrupt JSON, missing file, altered hash: verify fails
- Path traversal rejected, existing destination fails safe
- Suspension survives restart, resume rejects reused PID
- Backup root outside monitored folder

Engine private. Authorized testing only.
