# Changelog

## 1.0.1 (2026-12-18)
- Log rotation no longer hides file errors with the @ operator. Opening, gzipping and deleting a file now report a failure the same way as before, and the Magento code checks pass.
- Cleanup messages now go only to `var/log/log_db_cleaner.log`. Before, each line was also copied into `var/log/system.log`.

## 1.0.0 (2026-12-08)
- First release.
- Delete rows older than a set number of days from `report_event`, `report_viewed_product_index` and `report_compared_product_index`.
- Gzip and empty `var/log/*.log` files above a size limit, and delete those archives after a set number of days.
- Batched deletes of 1,000 rows by primary key with a time budget per run (default 120 seconds).
- `bin/magento mconnect:cleanup` command: dry run by default, `--execute` to delete, `--target` for one target.
- Daily cron job (default 03:30, configurable), runs only enabled targets and only when the main switch is on.
- Skip tables and columns that do not exist.
- Log each cleanup to `var/log/log_db_cleaner.log`.
- Everything off by default.
