# Check Point Hotfix Pre-Check

A read-only Bash script that checks whether a Check Point Gaia machine is ready for a Jumbo Hotfix upgrade, and saves a timestamped report.

It automates the **pre-upgrade checks** from a Jumbo Hotfix Plan of Action. Instead of running each command by hand on every machine, the engineer runs one script and gets a clear **READY / NOT READY** result.

> The script only reads information. It does not install, change or restart anything.

## Why this exists

During a planned R81.20 Jumbo Hotfix upgrade (Take 105 → Take 170) on a ClusterXL pair, the same health checks had to run on the management server and both gateways before the maintenance window. Doing this manually was slow and easy to get inconsistent. This script makes the checks repeatable and leaves a written record for each machine.

## What it checks

| # | Check | Command used | Fails when |
|---|---|---|---|
| 1 | Machine role | `cpprod_util` | Role cannot be detected |
| 2 | Version and installed take | `clish -c "show version all"`, `cpinfo -y all` | No Jumbo take found *(warning)* |
| 3 | Cluster state | `cphaprob state` | No Active **and** Standby member |
| 3 | Cluster interfaces | `cphaprob -a if` | Any interface is down |
| 3 | Sync health | `cphaprob syncstat` | Errors or lost updates *(warning)* |
| 4 | Disk space | `df -Pk` | `/var/log` below the required free space |
| 5 | Snapshots | `clish -c "show snapshots"` | No snapshot listed *(warning)* |
| 6 | CPU, memory, uptime | `cpstat os`, `uptime` | Recorded only |

Cluster checks are skipped automatically on a management server or a standalone gateway.

## Requirements

- Check Point Gaia, R81.20 (other R81.x versions should work but are untested)
- Expert mode (root)
- Run on each machine: management server first, then each gateway

## Usage

```bash
# Copy the script to the machine, then in expert mode:
chmod +x precheck.sh
./precheck.sh          # default: 10 GB free required on /var/log
./precheck.sh 15       # custom: 15 GB required
```

The report is saved to:

```
/var/log/precheck_<hostname>_<YYYYMMDD_HHMMSS>.txt
```

### Exit codes

| Code | Meaning |
|---|---|
| `0` | All checks passed: ready for upgrade |
| `1` | Warnings only: review with supervisor |
| `2` | One or more failures: do not upgrade |

## Example output

A shortened, sanitised run on a gateway (full file in [`examples/sample_report.txt`](examples/sample_report.txt)):

```
=== 3. Cluster health ===
1 (local)  <SYNC-IP-A>   100%   ACTIVE    GW-A
2          <SYNC-IP-B>   0%     STANDBY   GW-B
[PASS] Cluster has an Active and a Standby member
[PASS] All cluster interfaces are up
[PASS] No sync errors reported

=== 4. Disk space ===
/var/log: 38 GB free
[PASS] /var/log has enough free space

=== Summary ===
PASS: 6   WARN: 0   FAIL: 0
RESULT: READY FOR UPGRADE
```

## How it fits into the upgrade

1. Run `precheck.sh` on SMS-01, GW-A and GW-B.
2. Attach the three reports to the change record.
3. Proceed only if every machine returns `READY` (or warnings are approved).
4. Follow the Plan of Action: management server → standby gateway → failover → second gateway.

## Limitations

- Output parsing is based on R81.20 command formats; future versions may change the wording.
- It checks that snapshots **exist**, not that they are recent or restorable. Confirm that manually.
- It does not verify the downloaded hotfix package. Use `installer verify` in clish for that.
- Maestro (MHO/SGM) environments are not covered.

## Testing

The script was tested against mocked Check Point commands for both a healthy cluster (exit `0`) and a failing cluster with a member down, an interface down and lost sync updates (exit `2`).

## Author

Biplav Bhandari, Jr. Network & Security Administrator
Written during a work placement as part of hotfix upgrade preparation.

All hostnames, IP addresses and organisation-specific details are replaced with placeholders.

## License

MIT
