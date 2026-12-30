---
name: database-backup-and-recovery
description: Design, automate, and test database backup, point-in-time recovery (PITR), and disaster recovery plans. Use when setting up production databases or migration safety nets.
---

# Database Backup and Recovery

## Workflow
1. Define RPO (maximum acceptable data loss) and RTO (maximum acceptable downtime).
2. Configure automated full + incremental/WAL backups stored off-host with encryption and retention policies.
3. Document step-by-step restore commands for full restore, single-table recovery, and PITR.
4. Schedule automated restore drills into an isolated environment — an untested backup is not a backup.
5. Monitor backup age, size anomalies, and checksum integrity with alerts.
