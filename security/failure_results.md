# Vault Failure Test Results

Run at: 2026-11-24 18:44:39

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
innodb_encryption_threads	0
```

## A. Vault refuses access, MariaDB running

| Time | read customers | read accounts | read transactions | write (insert) | create new table |
|---|---|---|---|---|---|
| 0s | OK | OK | OK | OK | OK |
| 30s | OK | OK | OK | OK | OK |
| 61s | OK | OK | OK | OK | FAIL |
| 92s | OK | OK | OK | OK | FAIL |

Errors seen:
- **create new table**: `-------------- CREATE TABLE vf_new_table_4 (id INT PRIMARY KEY) ENGINE=InnoDB --------------  ERROR 1105 (HY000) at line 1: hashicorp: Unable to get key data`
- **create new table**: `-------------- CREATE TABLE vf_new_table_5 (id INT PRIMARY KEY) ENGINE=InnoDB --------------  ERROR 1105 (HY000) at line 1: hashicorp: Unable to get key data`

## B. Vault unreachable, MariaDB running

| Time | read customers | read accounts | read transactions | write (insert) | create new table |
|---|---|---|---|---|---|
| 0s | OK | OK | OK | OK | OK |
| 31s | OK | OK | OK | OK | OK |
| 61s | OK | OK | OK | OK | OK |
| 92s | OK | OK | OK | OK | OK |

## C. MariaDB restarts while Vault refuses access

- Container running after restart: **False**
- Server answering queries: **False** (waited 62s)

Relevant MariaDB log lines:
```
2026-11-24 17:43:34 0 [ERROR] Plugin 'hashicorp_key_management' init function returned error.
2026-11-24 17:43:34 0 [ERROR] Plugin 'hashicorp_key_management' registration as a ENCRYPTION failed.
2026-11-24 17:43:34 0 [ERROR] InnoDB: cannot enable encryption, encryption plugin is not available
2026-11-24 17:43:34 0 [ERROR] Plugin 'InnoDB' registration as a STORAGE ENGINE failed.
2026-11-24 17:43:34 0 [ERROR] Plugin 'hashicorp_key_management_cache' init function returned error.
2026-11-24 17:43:34 0 [ERROR] Plugin 'hashicorp_key_management_cache' registration as a INFORMATION SCHEMA failed.
2026-11-24 17:43:34 0 [ERROR] Failed to enable encryption of temporary files
2026-11-24 17:43:34 0 [ERROR] Aborting
```

## D. Recovery (access restored, MariaDB restarted)

- Server answering: **True** after 2s

| Time | read customers | read accounts | read transactions | write (insert) | create new table |
|---|---|---|---|---|---|
| 0s | OK | OK | OK | OK | OK |

- Data unchanged (CHECKSUM TABLE start vs end): **YES**
  - start: `encryption_test.customers	2113953775 encryption_test.accounts	1869731828 encryption_test.transactions	771748433`
  - end: `encryption_test.customers	2113953775 encryption_test.accounts	1869731828 encryption_test.transactions	771748433`

## Known MariaDB bug

MariaDB can crash in scenario A when background encryption threads are on. We ran the same test (`vault_failure_test.py`, scenario A: Vault refuses access while MariaDB keeps running) with different values of `innodb_encryption_threads` on MariaDB 13.0.2. Everything else in the setup was the same.

| | threads = 0 (default) | threads = 1, fresh start | threads = 4, fresh start | threads = 4, already running |
|---|---|---|---|---|
| Run | 2026-11-24 (this file, above) | 2026-12-01 ([failure_results_threads1.md](failure_results_threads1.md)) | 2026-11-09 ([failure_results_threads4.md](failure_results_threads4.md)), reproduced 2026-12-01 | 2026-12-01 ([failure_results_threads4_rerun.md](failure_results_threads4_rerun.md)) |
| Started from | – | fresh `start.sh` and data load | fresh `start.sh` and data load | the same container, right after the fresh-start run |
| MariaDB survives scenario A? | **Yes** | **No, crashed** | **No, crashed** | **Yes** |
| Reads and writes at 30s / 61s / 91s | OK / OK / OK | FAIL / FAIL / FAIL (container not running) | FAIL / FAIL / FAIL (container not running) | OK / OK / OK |
| Create new table | OK at 30s, FAIL from 61s | FAIL (container not running) | FAIL (container not running) | OK at 30s, FAIL from 61s |
| Crash log | none | [crash_log_threads1.txt](crash_log_threads1.txt) | [crash_log_threads4.txt](crash_log_threads4.txt) (2026-12-01) | none in scenario A |

**What happens, from the crash logs:**

1. The Vault policy is set to deny, so the plugin's key request gets `403 permission denied`.
2. The plugin logs `Unable to get key data` and has no valid key version to return.
3. A background encryption thread does not handle this. InnoDB hits the assertion `key_version != ENCRYPTION_KEY_VERSION_INVALID` in `fil0crypt.cc` (line 538) and aborts with `signal 6`.

**When it happens:** the crash depends on what the background threads are doing, not on how many there are.

- After a fresh start and data load, one thread crashed exactly like four. Both crashed within 30 seconds of Vault refusing access.
- With 0 threads, MariaDB stayed up.
- With 4 threads on a container that had already been running, MariaDB also stayed up and behaved like 0 threads. After that run, every tablespace showed `MIN_KEY_VERSION = CURRENT_KEY_VERSION` (5) and `ROTATING_OR_FLUSHING = 0` in `information_schema.INNODB_TABLESPACES_ENCRYPTION`, so the threads had no pages left to encrypt and no reason to ask Vault for a key.

Our explanation: the threads only crash when they are busy encrypting or rotating pages at the moment Vault refuses, which is the case after a fresh start. Normal queries handle a missing key with an error, but the background thread hits an assertion instead. This fits the results above, but we did not capture the rotation state at the moment of the crash, so the exact trigger is an explanation, not a measurement.

This matches the open MariaDB bug [MDEV-38141](https://jira.mariadb.org/browse/MDEV-38141) (same assertion, Hashicorp key management plugin, `innodb-encryption-threads=4`, `innodb-encryption-rotate-key-age=1`). Our runs show it also happens with a single thread. The same assertion has been reported before with other key plugins (e.g. [MDEV-9948](https://jira.mariadb.org/browse/MDEV-9948)).

**What this means in practice:** the risky window is whenever background threads are encrypting or re-encrypting pages, for example after a key rotation, after a restart, or while enabling encryption. Vault must stay reachable and allow access during that window. Keeping `innodb_encryption_threads = 0` avoids the crash, but background threads are what re-encrypt existing pages after a key rotation, so with 0 threads a new key in Vault is not applied to data already on disk.

**Limits of this comparison:**

- The table for the 2026-12-01 fresh-start threads = 4 run was not saved as a file. The terminal output (A: all checks FAIL from 30s, then MariaDB down) and the assertion at 16:45:09 UTC in `crash_log_threads4.txt` show the same crash as the 2026-11-09 run, so the 2026-11-09 file is kept as the result table.
- The 2026-11-09 run was made with an earlier version of the script, which did not record the thread setting in its output. It also failed scenario B, most likely because that version did not restart MariaDB after the crash in A. In the 2026-12-01 runs the script restarted MariaDB after A, and B passed.
- Scenario C, where MariaDB restarts while Vault refuses access, is a separate and expected behaviour: MariaDB refuses to start rather than run without its keys. With threads on, the restart attempt also logged the same assertion before aborting.
