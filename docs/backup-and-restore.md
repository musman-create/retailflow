
# RetailFlow Database Backup and Restore

## 1. Overview

RetailFlow uses automated PostgreSQL database backups to protect production data and support recovery in case of data loss or database failure.

The backup process runs on the AWS EC2 production instance and stores backup files in Amazon S3.

A scheduled shell script performs the database backup, while a cron job automates its execution.

Database restoration has also been tested to verify that backed-up data can be recovered.

## 2. Backup Architecture

The backup process uses the following components:

| Component | Purpose |
|---|---|
| PostgreSQL 16 | Production database |
| EC2 instance | Runs the backup script |
| Bash script | Automates database backup |
| Cron | Schedules daily backups |
| Amazon S3 | Stores backup files outside the EC2 instance |
| IAM instance role | Provides AWS permissions for backup uploads |

### Backup Flow

```text
RetailFlow PostgreSQL Database
              |
              v
       Backup Script
              |
              v
      Database Dump
              |
              v
     Compressed Backup
              |
              v
        Amazon S3
              |
              v
     Off-instance Storage
```

## 3. PostgreSQL Database

RetailFlow uses PostgreSQL 16 as its production database.

The database runs in a Docker container on the AWS EC2 instance.

### Database Configuration

| Setting | Configuration |
|---|---|
| Database engine | PostgreSQL |
| Version | 16 |
| Container | `retailflow-aws-postgres` |
| Database name | `retailflow` |
| Docker volume | `retailflow_aws_postgres_data` |
| Network access | Internal Docker network |

The database communicates with the Spring Boot application through the application Docker network.

The PostgreSQL port is not directly published to the public interface.

## 4. Backup Script

A Bash script automates the PostgreSQL database backup process.

The script is maintained on the EC2 instance at:

`/home/ec2-user/retailflow-backups/backup.sh`

The script is responsible for creating database backup files and uploading them to the configured Amazon S3 backup bucket.

### Backup Process

The backup workflow includes:

1. Accessing the production PostgreSQL database.
2. Creating a database dump.
3. Preparing the backup file for storage.
4. Uploading the backup to Amazon S3.
5. Keeping a copy outside the EC2 instance.

Using Amazon S3 provides off-instance backup storage, helping protect database backups if the EC2 instance becomes unavailable.

## 5. Automated Backup Scheduling

The backup script is scheduled through the Linux cron service.

The current schedule runs the backup every day at 2:00 AM.

### Cron Configuration

```cron
0 2 * * * /home/ec2-user/retailflow-backups/backup.sh
```

This schedule means:

| Field | Value | Meaning |
|---|---|---|
| Minute | `0` | At minute zero |
| Hour | `2` | At 2 AM |
| Day of month | `*` | Every day |
| Month | `*` | Every month |
| Day of week | `*` | Every day of the week |

The cron schedule uses the EC2 instance's configured system timezone.

## 6. Amazon S3 Backup Storage

Amazon S3 is used to store database backups outside the production EC2 instance.

This provides an additional layer of protection beyond the PostgreSQL Docker volume.

### S3 Backup Responsibilities

Amazon S3 provides:

- Off-instance database backup storage.
- Durable object storage.
- Access control through AWS IAM.
- Separation between the production database and its backup files.

The backup script uploads files to the configured S3 backup bucket.

The bucket name and other environment-specific details are kept out of the public project documentation.

## 7. IAM Permissions

The EC2 instance uses an IAM instance profile associated with the `RetailFlowEC2BackupRole` role.

This role provides AWS permissions required by the backup process to upload database backup files to Amazon S3.

### IAM Security

The implementation uses an EC2 instance role instead of storing long-term AWS access keys in the backup script.

This allows the AWS CLI and other supported AWS services on the instance to obtain temporary credentials through the instance profile.

IAM permissions should follow the principle of least privilege.

The role should only have the S3 permissions required by the backup workflow.

## 8. Backup Storage and Persistence

The production PostgreSQL database uses a Docker named volume:

`retailflow_aws_postgres_data`

This volume preserves database files when the PostgreSQL container is recreated.

However, Docker volume persistence alone is not a complete backup strategy.

A separate database backup stored in Amazon S3 provides protection outside the EC2 host.

The combination of persistent Docker storage and off-instance S3 backups improves the ability to recover production data.

## 9. Database Restore Procedure

Database restoration is the process of recovering PostgreSQL data from a previously created backup.

A restore operation should be performed carefully because restoring a database can overwrite or replace existing data.

### General Recovery Steps

1. Identify the required backup file in Amazon S3.
2. Download the backup file to the EC2 instance or another controlled recovery environment.
3. Confirm that the backup file is available and usable.
4. Prepare the PostgreSQL database for restoration.
5. Restore the backup using the appropriate PostgreSQL restore utility.
6. Verify the recovered database contents.
7. Confirm that the RetailFlow application can connect to the restored database.

### Restore Command Examples

For a plain SQL dump, PostgreSQL's `psql` utility can be used.

Example:

```bash
psql -U retailflow -d retailflow -f backup.sql
```

For a custom-format PostgreSQL dump, use `pg_restore`.

Example:

```bash
pg_restore -U retailflow -d retailflow backup.dump
```

These are general PostgreSQL examples. The correct command depends on the actual backup format produced by the backup script.

A restore should first be tested in a separate recovery environment or against an intentionally prepared database. Do not run a restore against the live production database without a recovery plan.

## 10. Database Restore Testing

A database restore test has been performed to verify that backed-up RetailFlow data can be recovered.

The restored database was checked to confirm that important application tables contained the expected records.

### Restore Validation Results

| Database table | Restored record count |
|---|---:|
| Products | 3 |
| Customers | 2 |
| Orders | 3 |
| Order items | 3 |
| Inventory movements | 10 |

These results demonstrate that the tested backup contained recoverable application data.

Restore testing is important because a backup should not be considered reliable until its contents have been successfully recovered and checked.

## 11. Backup Security

The backup implementation includes several security considerations:

- Backup files are stored outside the production EC2 instance.
- Amazon S3 is used for off-instance storage.
- IAM instance roles provide AWS access.
- Long-term AWS access keys are not stored in the backup script.
- Database access is handled within the production environment.
- Backup bucket access should be restricted to authorized identities.
- Database credentials and sensitive configuration values should not be committed to GitHub.

Additional protection can be provided through S3 encryption, restricted bucket policies, versioning, and lifecycle management.

## 12. Recovery Considerations

A reliable recovery process should consider more than simply having a backup file.

Important recovery considerations include:

Availability of recent backup files.

Access to the S3 backup bucket.

Availability of the PostgreSQL database service.

Correct database credentials.

Compatibility between the backup and PostgreSQL version.

Successful restoration of application data.

Application connectivity after restoration.

Regular restore tests help identify problems before an actual production recovery is required.

## 13. Future Improvements

Potential improvements to the backup and recovery process include:

Introduce S3 lifecycle policies for backup retention.

Enable and verify S3 bucket versioning.

Confirm encryption requirements for backup objects.

Add backup success and failure notifications.

Monitor the scheduled backup job through Grafana.

Automate backup integrity checks.

Perform scheduled restore tests.

Document recovery time and recovery point objectives.

Consider cross-region backup storage for disaster recovery.

## 14. Summary

RetailFlow uses a scheduled PostgreSQL backup process to protect production database data.

A Bash script runs daily through cron and uploads backup files to Amazon S3 using the EC2 instance's IAM role.

The database restore process has been tested, and record counts were verified for products, customers, orders, order items, and inventory movements.

This implementation demonstrates practical database backup automation, cloud storage integration, IAM-based access, and database recovery testing in an AWS production environment.
