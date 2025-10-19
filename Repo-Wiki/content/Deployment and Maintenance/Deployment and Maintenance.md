# Deployment and Maintenance

<cite>
**Referenced Files in This Document**   
- [database.php](file://config/database.php)
- [filesystems.php](file://config/filesystems.php)
- [queue.php](file://config/queue.php)
- [logging.php](file://config/logging.php)
- [Kernel.php](file://app/Console/Kernel.php)
- [composer.json](file://composer.json)
- [app.php](file://config/app.php)
</cite>

## Table of Contents
1. [Deployment Options](#deployment-options)
2. [Backup and Restore Procedures](#backup-and-restore-procedures)
3. [Update Procedures](#update-procedures)
4. [Monitoring and Logging Setup](#monitoring-and-logging-setup)
5. [Configuration Files Implementation](#configuration-files-implementation)
6. [Common Maintenance Tasks](#common-maintenance-tasks)
7. [Performance Tuning and Scaling](#performance-tuning-and-scaling)
8. [Disaster Recovery Planning](#disaster-recovery-planning)

## Deployment Options

ERPGo SaaS can be deployed across multiple hosting environments to suit different infrastructure needs and scalability requirements. The application is built on Laravel 11 and requires PHP 8.2 or higher, making it compatible with modern hosting platforms.

**Shared Hosting**: Suitable for small-scale deployments with limited traffic. Requires support for PHP 8.2+, MySQL/MariaDB, and Composer. The `public` directory serves as the web root. Ensure `storage` and `bootstrap/cache` directories are writable.

**VPS (Virtual Private Server)**: Recommended for medium-sized deployments requiring greater control. Allows full configuration of Nginx/Apache, PHP-FPM, Redis, and database services. Enables background queue processing via Supervisor for improved performance.

**Cloud Platforms**: Ideal for scalable SaaS deployments. Fully compatible with AWS, Google Cloud, Azure, and DigitalOcean. Supports S3-compatible storage (including Wasabi) through the filesystem configuration. Database configuration supports MySQL, PostgreSQL, MariaDB, and SQL Server.

The `composer.json` file defines all required PHP extensions and dependencies, ensuring consistent deployment across environments. Laravel's environment-based configuration via `.env` files allows seamless transitions between development, staging, and production environments.

**Section sources**
- [composer.json](file://composer.json#L0-L105)
- [app.php](file://config/app.php#L0-L100)

## Backup and Restore Procedures

### Database Backup and Restore
The application uses Laravel's standard database configuration supporting MySQL, PostgreSQL, MariaDB, and SQL Server. Regular backups should be performed using native database tools:

For MySQL/MariaDB:
```bash
mysqldump -u [username] -p[password] [database_name] > backup.sql
mysql -u [username] -p[password] [database_name] < backup.sql
```

For PostgreSQL:
```bash
pg_dump [database_name] > backup.sql
psql [database_name] < backup.sql
```

### File Storage Backup
The application stores uploaded files in the `storage/app/public` directory, linked to `public/storage` via symbolic links. The `filesystems.php` configuration supports local and cloud storage (S3, Wasabi). Back up the entire `storage` directory regularly.

For cloud storage, ensure bucket versioning is enabled for point-in-time recovery. Use AWS CLI or equivalent tools for automated backups:
```bash
aws s3 sync storage/app/public s3://your-bucket-name/
```

Automated backup scripts should be scheduled via cron jobs or equivalent scheduling systems.

**Section sources**
- [database.php](file://config/database.php#L0-L173)
- [filesystems.php](file://config/filesystems.php#L0-L84)

## Update Procedures

### Version Compatibility
ERPGo SaaS follows Laravel's release cycle and requires PHP 8.2+. Before updating, verify compatibility with current PHP version, database engine, and installed extensions. The `composer.json` file specifies all dependencies and their version constraints.

### Migration Scripts
Database schema changes are managed through Laravel migrations located in `database/migrations`. When updating:
1. Backup database and files
2. Run `php artisan migrate` to apply new migrations
3. Clear configuration cache with `php artisan config:clear`
4. Clear route cache with `php artisan route:clear`
5. Clear view cache with `php artisan view:clear`

Custom update procedures may be required for major version upgrades. Always test updates in a staging environment before applying to production.

The application includes a comprehensive migration system that tracks executed migrations in the `migrations` table, preventing duplicate execution and ensuring schema consistency.

**Section sources**
- [database.php](file://config/database.php#L150-L173)
- [composer.json](file://composer.json#L0-L105)

## Monitoring and Logging Setup

### Laravel Logging System
The application uses Laravel's Monolog-based logging system configured in `logging.php`. Multiple channels are available:
- **Single**: Writes to `storage/logs/laravel.log`
- **Daily**: Rotates logs daily, keeping 14 days of history
- **Slack**: Sends critical errors to Slack via webhook
- **Papertrail**: Integrates with Papertrail for cloud-based log management
- **PayTabs**: Dedicated log channel for PayTabs payment gateway

Log levels can be configured via the `LOG_LEVEL` environment variable. The default channel is "stack" which aggregates multiple channels.

### External Monitoring Services
The system supports integration with external monitoring through:
- **Slack notifications** for critical errors
- **Papertrail** for centralized log management
- **Redis** for queue monitoring
- **Database logging** for failed jobs

Configure `LOG_SLACK_WEBHOOK_URL` in the `.env` file to enable Slack alerts. For production environments, configure daily log rotation and log rotation to prevent disk space issues.

**Section sources**
- [logging.php](file://config/logging.php#L0-L128)
- [queue.php](file://config/queue.php#L0-L111)

## Configuration Files Implementation

### Database Configuration
The `database.php` configuration file defines connections for MySQL, PostgreSQL, MariaDB, SQLite, and SQL Server. The default connection is specified by the `DB_CONNECTION` environment variable. Each connection uses environment variables for host, database name, username, and password, enabling secure configuration management.

### Filesystems Configuration
The `filesystems.php` file configures storage disks:
- **Local**: Default disk using `storage_path('/')`
- **Public**: For publicly accessible files in `storage/app/public`
- **S3**: Amazon S3 integration with AWS credentials
- **Wasabi**: Wasabi S3-compatible storage configuration

The `links` array defines symbolic links, with `public/storage` pointing to `storage/app/public` for serving user uploads.

### Queue Configuration
The `queue.php` file configures job processing with support for:
- **Sync**: Synchronous processing (default)
- **Database**: Database-backed queue
- **Redis**: Redis-backed queue for high-performance processing
- **SQS**: Amazon Simple Queue Service

Failed jobs are logged to the `failed_jobs` table. The configuration supports job batching and retry mechanisms.

**Section sources**
- [database.php](file://config/database.php#L0-L173)
- [filesystems.php](file://config/filesystems.php#L0-L84)
- [queue.php](file://config/queue.php#L0-L111)

## Common Maintenance Tasks

### Cache Management
Clear application caches using Artisan commands:
- `php artisan config:clear` - Clear configuration cache
- `php artisan route:clear` - Clear route cache
- `php artisan view:clear` - Clear compiled views
- `php artisan cache:clear` - Clear application cache
- `php artisan optimize:clear` - Clear all caches

### Database Optimization
Regularly optimize database performance:
- Run `php artisan schedule:run` to execute scheduled tasks
- Clean up old sessions and logs
- Optimize database tables (MySQL: `OPTIMIZE TABLE`)
- Monitor and optimize slow queries

### System Health Checks
Implement regular health checks:
- Verify database connectivity
- Check disk space usage
- Monitor queue processing
- Test email delivery
- Validate backup integrity

The `Kernel.php` file in `app/Console` defines scheduled tasks, though currently no tasks are defined. This can be extended to include regular maintenance jobs.

**Section sources**
- [Kernel.php](file://app/Console/Kernel.php#L0-L32)
- [database.php](file://config/database.php#L0-L173)

## Performance Tuning and Scaling

### Performance Optimization
- Enable OPcache for PHP
- Use Redis for cache and session storage
- Configure database indexing for frequently queried columns
- Implement queue workers for background processing
- Enable Gzip compression on the web server
- Use CDN for static assets

### Scaling Strategies
**Vertical Scaling**: Increase server resources (CPU, RAM, SSD) for growing workloads.

**Horizontal Scaling**: Deploy multiple application instances behind a load balancer. Use Redis for session sharing and queue coordination.

**Database Scaling**: Use read replicas for database scaling. Implement connection pooling for high-concurrency environments.

**Queue Processing**: Use Supervisor to manage multiple queue workers processing jobs from Redis or database queues.

The application's modular architecture (evident in the `Modules` directory structure) supports feature-based scaling and independent deployment of components.

**Section sources**
- [queue.php](file://config/queue.php#L0-L111)
- [database.php](file://config/database.php#L0-L173)
- [filesystems.php](file://config/filesystems.php#L0-L84)

## Disaster Recovery Planning

### Recovery Strategy
Implement a comprehensive disaster recovery plan including:
- **Regular Backups**: Daily database backups and file storage backups
- **Offsite Storage**: Store backups in geographically separate locations
- **Recovery Point Objective (RPO)**: Maximum acceptable data loss (configure backup frequency accordingly)
- **Recovery Time Objective (RTO)**: Maximum acceptable downtime

### High Availability Configuration
For mission-critical deployments:
- Use cloud platforms with multi-zone deployment
- Configure database replication
- Implement load balancing across multiple application servers
- Use managed Redis and database services
- Enable auto-scaling based on traffic patterns

### Emergency Procedures
1. **Immediate Response**: Isolate affected systems
2. **Assessment**: Determine scope and cause of failure
3. **Recovery**: Restore from backups or failover to secondary systems
4. **Validation**: Verify data integrity and application functionality
5. **Post-Mortem**: Document incident and improve recovery procedures

Regular disaster recovery drills should be conducted to ensure team readiness and procedure effectiveness.

**Section sources**
- [database.php](file://config/database.php#L0-L173)
- [filesystems.php](file://config/filesystems.php#L0-L84)
- [queue.php](file://config/queue.php#L0-L111)