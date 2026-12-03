# Vault Failure Test: MariaDB 10.11 (Aarya)

**Question:** Is the scenario A crash (Vault refuses access while `innodb_encryption_threads = 4`) specific to MariaDB 13.0.2?

**Answer: no.** It happens the same way on MariaDB 10.11, so it is not version-specific.

## Setup

- `SELECT VERSION();` → `10.11.20-MariaDB-ubu2204-log` (source revision `520b19798e0efd2424f71e504aef0eab4e238a4a`)
- Run on a separate test branch: only `mariadb/Dockerfile` was changed, from `FROM mariadb:13.0.2` to `FROM mariadb:10.11`. That change is **not** part of main.
- The Vault plugin loaded on 10.11 (`mariadb/start.sh`: "PASS hashicorp plugin is active"), and all three tables were encrypted.
- Fresh load: 10,000 customers, 50,000 accounts, 500,000 transactions.
- `SET GLOBAL innodb_encryption_threads = 4` before running `python3 security/vault_failure_test.py` (2026-12-04).

## Result

| | MariaDB 13.0.2 (`failure_results_threads4.md`) | MariaDB 10.11.20 (this run) |
|---|---|---|
| Scenario A, Vault refuses access | Crash (signal 6) | Crash (signal 6): new table fails at 61 s, server down by 92 s |
| Assertion | `fil0crypt.cc` line 538 | `fil0crypt.cc` line 537 |
| Failing check | `key_version != ENCRYPTION_KEY_VERSION_INVALID` | `key_version != ENCRYPTION_KEY_VERSION_INVALID` |
| B, C, D | B ok, C does not start, D recovers with data unchanged | Same |

Crash log lines (from `docker logs mariadb`):
```
InnoDB: Assertion failure in file ./storage/innobase/fil/fil0crypt.cc line 537
InnoDB: Failing assertion: key_version != ENCRYPTION_KEY_VERSION_INVALID
[ERROR] mariadbd got signal 6 ;
Server version: 10.11.20-MariaDB-ubu2204-log source revision: 520b19798e0efd2424f71e504aef0eab4e238a4a
```

## Conclusion

The crash is the same assertion in the background encryption/key-rotation code (`fil0crypt.cc`) on both 10.11 (LTS) and 13.0.2. When the plugin cannot get a key from Vault, the encryption threads receive an invalid key version and InnoDB aborts instead of handling the error. Upgrading or downgrading MariaDB does not avoid it. The mitigation in `security/README.md` still applies: check Vault is healthy before rotating, and set `innodb_encryption_threads` back to 0 as soon as rotation finishes.

## Full output of `vault_failure_test.py` (MariaDB 10.11)

Run at: 2026-12-04 00:12:54

Vault was never stopped or sealed. Failures were simulated by temporarily denying MariaDB's Vault policy (refused) or disconnecting the MariaDB container from the network (unreachable). Each check: reads on all three tables, an insert, and creating a new encrypted table.

Plugin settings:
```
hashicorp_key_management_cache_timeout	9223372036854775807
hashicorp_key_management_cache_version_timeout	60000
hashicorp_key_management_caching_enabled	ON
hashicorp_key_management_check_kv_version	ON
hashicorp_key_management_max_retries	3
hashicorp_key_management_timeout	15
hashicorp_key_management_use_cache_on_timeout	ON
hashicorp_key_management_vault_ca	
hashicorp_key_management_vault_url	http://host.docker.internal:8200/v1/mariadb
innodb_encryption_rotate_key_age	1
innodb_encryption_rotation_iops	100
innodb_encryption_threads	4
```

## A. Vault refuses access, MariaDB running

| Time | read customers | read accounts | read transactions | write (insert) | create new table |
|---|---|---|---|---|---|
| 0s | OK | OK | OK | OK | OK |
| 30s | OK | OK | OK | OK | OK |
| 61s | OK | OK | OK | OK | FAIL |
| 92s | FAIL | FAIL | FAIL | FAIL | FAIL |

Errors seen:
- **create new table**: `-------------- CREATE TABLE vf_new_table_4 (id INT PRIMARY KEY) ENGINE=InnoDB --------------  ERROR 1105 (HY000) at line 1: hashicorp: Unable to get key data`
- **create new table**: `Error response from daemon: container ebc0e0f4ad2c2e0448e8eb53df268f3b0bcffcfa497021d51fcae8b6487250d3 is not running`
- **read accounts**: `Error response from daemon: container ebc0e0f4ad2c2e0448e8eb53df268f3b0bcffcfa497021d51fcae8b6487250d3 is not running`
- **read customers**: `Error response from daemon: container ebc0e0f4ad2c2e0448e8eb53df268f3b0bcffcfa497021d51fcae8b6487250d3 is not running`
- **read transactions**: `Error response from daemon: container ebc0e0f4ad2c2e0448e8eb53df268f3b0bcffcfa497021d51fcae8b6487250d3 is not running`
- **write (insert)**: `Error response from daemon: container ebc0e0f4ad2c2e0448e8eb53df268f3b0bcffcfa497021d51fcae8b6487250d3 is not running`

**MariaDB was not running after this scenario (it crashed or shut down).**

## B. Vault unreachable, MariaDB running

| Time | read customers | read accounts | read transactions | write (insert) | create new table |
|---|---|---|---|---|---|
| 0s | OK | OK | OK | OK | OK |
| 30s | OK | OK | OK | OK | OK |
| 61s | OK | OK | OK | OK | OK |
| 91s | OK | OK | OK | OK | OK |

## C. MariaDB restarts while Vault refuses access

- Container running after restart: **False**
- Server answering queries: **False** (waited 62s)

Relevant MariaDB log lines:
```
2026-12-03 23:11:50 0 [Warning] mariadbd: hashicorp: Hashicorp server error: 403, response: {"errors":["1 error occurred:\n\t* permission denied\n\n"]}
2026-12-03 23:11:50 0 [ERROR] mariadbd: hashicorp: Unable to get storage options for "http://host.docker.internal:8200/v1/sys/mounts/mariadb/tune"
2026-12-03 23:11:50 0 [ERROR] Plugin 'hashicorp_key_management' init function returned error.
2026-12-03 23:11:50 0 [ERROR] Plugin 'hashicorp_key_management' registration as a ENCRYPTION failed.
2026-12-03 23:11:50 0 [ERROR] InnoDB: cannot enable encryption, encryption plugin is not available
2026-12-03 23:11:50 0 [ERROR] Plugin 'InnoDB' registration as a STORAGE ENGINE failed.
2026-12-03 23:11:50 0 [ERROR] Failed to enable encryption of temporary files
2026-12-03 23:11:50 0 [ERROR] Aborting
```

## D. Recovery (access restored, MariaDB restarted)

- Server answering: **True** after 2s

| Time | read customers | read accounts | read transactions | write (insert) | create new table |
|---|---|---|---|---|---|
| 0s | OK | OK | OK | OK | OK |

- Data unchanged (CHECKSUM TABLE start vs end): **YES**
  - start: `encryption_test.customers	1663770244 encryption_test.accounts	1153411247 encryption_test.transactions	1007219`
  - end: `encryption_test.customers	1663770244 encryption_test.accounts	1153411247 encryption_test.transactions	1007219`

