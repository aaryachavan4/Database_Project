# Vault Failure Test Results

Run at: 2026-12-01 16:37:17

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
innodb_encryption_threads	1
```

## A. Vault refuses access, MariaDB running

| Time | read customers | read accounts | read transactions | write (insert) | create new table |
|---|---|---|---|---|---|
| 0s | OK | OK | OK | OK | OK |
| 30s | FAIL | FAIL | FAIL | FAIL | FAIL |
| 61s | FAIL | FAIL | FAIL | FAIL | FAIL |
| 91s | FAIL | FAIL | FAIL | FAIL | FAIL |

Errors seen:
- **create new table**: `Error response from daemon: container b6ea77f9c61137c68bc991f581eb10bbb3174a5e5a17a4686b1c256123cdefe6 is not running`
- **read accounts**: `Error response from daemon: container b6ea77f9c61137c68bc991f581eb10bbb3174a5e5a17a4686b1c256123cdefe6 is not running`
- **read customers**: `Error response from daemon: container b6ea77f9c61137c68bc991f581eb10bbb3174a5e5a17a4686b1c256123cdefe6 is not running`
- **read transactions**: `Error response from daemon: container b6ea77f9c61137c68bc991f581eb10bbb3174a5e5a17a4686b1c256123cdefe6 is not running`
- **write (insert)**: `Error response from daemon: container b6ea77f9c61137c68bc991f581eb10bbb3174a5e5a17a4686b1c256123cdefe6 is not running`

**MariaDB was not running after this scenario (it crashed or shut down).**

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
2026-12-01 15:36:12 0 [ERROR] Plugin 'hashicorp_key_management' init function returned error.
2026-12-01 15:36:12 0 [ERROR] Plugin 'hashicorp_key_management' registration as a ENCRYPTION failed.
2026-12-01 15:36:12 0 [ERROR] InnoDB: cannot enable encryption, encryption plugin is not available
2026-12-01 15:36:12 0 [ERROR] Plugin 'InnoDB' registration as a STORAGE ENGINE failed.
2026-12-01 15:36:12 0 [ERROR] Plugin 'hashicorp_key_management_cache' init function returned error.
2026-12-01 15:36:12 0 [ERROR] Plugin 'hashicorp_key_management_cache' registration as a INFORMATION SCHEMA failed.
2026-12-01 15:36:12 0 [ERROR] Failed to enable encryption of temporary files
2026-12-01 15:36:12 0 [ERROR] Aborting
```

## D. Recovery (access restored, MariaDB restarted)

- Server answering: **True** after 2s

| Time | read customers | read accounts | read transactions | write (insert) | create new table |
|---|---|---|---|---|---|
| 0s | OK | OK | OK | OK | OK |

- Data unchanged (CHECKSUM TABLE start vs end): **YES**
  - start: `encryption_test.customers	539742230 encryption_test.accounts	1423703920 encryption_test.transactions	1291061908`
  - end: `encryption_test.customers	539742230 encryption_test.accounts	1423703920 encryption_test.transactions	1291061908`

