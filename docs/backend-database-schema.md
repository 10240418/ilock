# iLock Backend Database Schema

> 本文档及本仓库所有 .md 文件中均不得使用 emoji。

## `admin_users`

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `id` | bigint | pk, auto_increment |
| `username` | varchar(64) | not null, unique |
| `password` | varchar(255) | not null |
| `status` | varchar(16) | not null, default `'active'` |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

索引：

- unique(`username`)
- index(`status`)

## `apps`

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `id` | bigint | pk, auto_increment |
| `app_name` | varchar(128) | not null |
| `access_id` | varchar(64) | not null, unique |
| `access_key` | varchar(255) | not null |
| `status` | varchar(16) | not null, default `'active'` |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

索引：

- unique(`access_id`)
- index(`status`)

## `app_tokens`

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `id` | bigint | pk, auto_increment |
| `app_id` | bigint | not null |
| `access_token` | varchar(255) | not null, unique |
| `expires_at` | datetime | not null |
| `created_at` | datetime | not null |

索引：

- unique(`access_token`)
- index(`app_id`)
- index(`expires_at`)

## `devices`

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `id` | bigint | pk, auto_increment |
| `app_id` | bigint | null |
| `device_uuid` | char(36) | not null, unique |
| `status` | varchar(16) | not null, default `'active'` |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

索引：

- unique(`device_uuid`)
- unique(`lock_uuid`)
- index(`app_id`)
- index(`online_status`)

## `device_passwords`

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `id` | bigint | pk, auto_increment |
| `device_id` | bigint | not null |
| `passwd_id` | int unsigned | not null |
| `passwd` | varchar(64) | not null |
| `is_admin` | tinyint(1) | not null, default `0` |
| `status` | varchar(16) | not null, default `'pending'` |
| `last_seq_id` | varchar(64) | null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

索引：

- unique(`device_id`, `passwd_id`)
- index(`status`)
- index(`last_seq_id`)

## `device_rfids`

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `id` | bigint | pk, auto_increment |
| `device_id` | bigint | not null |
| `ic_id` | varchar(64) | not null |
| `ic_msg` | varchar(128) | not null |
| `is_admin` | tinyint(1) | not null, default `0` |
| `status` | varchar(16) | not null, default `'pending'` |
| `last_seq_id` | varchar(64) | null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

索引：

- unique(`device_id`, `ic_id`)
- index(`status`)
- index(`last_seq_id`)

## `device_qrcodes`

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `id` | bigint | pk, auto_increment |
| `device_id` | bigint | not null |
| `qrcode_id` | varchar(64) | not null |
| `qrcode_msg` | varchar(128) | not null |
| `is_admin` | tinyint(1) | not null, default `0` |
| `status` | varchar(16) | not null, default `'pending'` |
| `last_seq_id` | varchar(64) | null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

索引：

- unique(`device_id`, `qrcode_id`)
- index(`status`)
- index(`last_seq_id`)

## `device_operations`

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `id` | bigint | pk, auto_increment |
| `seq_id` | varchar(64) | not null, unique |
| `device_id` | bigint | not null |
| `operator_type` | varchar(16) | not null |
| `operator_id` | varchar(64) | null |
| `operation_type` | varchar(32) | not null |
| `target_type` | varchar(16) | null |
| `target_id` | varchar(64) | null |
| `mqtt_req_topic` | varchar(255) | not null |
| `mqtt_req_payload` | json | not null |
| `mqtt_res_topic` | varchar(255) | null |
| `mqtt_res_payload` | json | null |
| `result_code` | int | null |
| `status` | varchar(16) | not null, default `'pending'` |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
| `responded_at` | datetime | null |

索引：

- unique(`seq_id`)
- index(`device_id`, `created_at`)
- index(`status`)
- index(`operation_type`)
