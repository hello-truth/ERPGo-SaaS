# Deployment Options

<cite>
**Referenced Files in This Document**   
- [database.php](file://config/database.php)
- [filesystems.php](file://config/filesystems.php)
- [queue.php](file://config/queue.php)
- [app.php](file://config/app.php)
- [mail.php](file://config/mail.php)
- [services.php](file://config/services.php)
- [session.php](file://config/session.php)
- [cache.php](file://config/cache.php)
- [sanctum.php](file://config/sanctum.php)
- [vite.config.js](file://vite.config.js)
- [webpack.mix.js](file://webpack.mix.js)
- [composer.json](file://composer.json)
- [package.json](file://package.json)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Deployment Environments Overview](#deployment-environments-overview)
3. [Environment Configuration](#environment-configuration)
4. [Database Configuration](#database-configuration)
5. [Filesystem Configuration](#filesystem-configuration)
6. [Queue Configuration](#queue-configuration)
7. [Asset Compilation Setup](#asset-compilation-setup)
8. [Deployment Scripts and CI/CD](#deployment-scripts-and-ci/cd)
9. [Performance and Scaling Considerations](#performance-and-scaling-considerations)

## Introduction
ERPGo SaaS is a comprehensive business management solution built on the Laravel framework, designed to support multiple deployment environments including shared hosting, VPS, and major cloud platforms. This document provides detailed guidance on configuring and deploying ERPGo SaaS across different infrastructure options, covering environment-specific settings, database configurations, filesystem options, queue drivers, and asset compilation processes. The application supports flexible deployment strategies to accommodate various scalability requirements and operational constraints.

## Deployment Environments Overview
ERPGo SaaS can be deployed in multiple environments ranging from shared hosting to cloud platforms. The application architecture supports different deployment models with varying levels of control and scalability. Shared hosting environments require minimal configuration but offer limited performance and scalability. VPS deployments provide greater control over server configuration and resource allocation. Cloud platform deployments (AWS, Google Cloud, Azure) offer the highest level of scalability, reliability, and advanced service integration capabilities. The Laravel-based architecture ensures consistent behavior across all deployment environments while allowing environment-specific optimizations.

**Section sources**
- [app.php](file://config/app.php#L0-L192)
- [composer.json](file://composer.json)

## Environment Configuration
The ERPGo SaaS application uses Laravel's environment configuration system with settings managed through .env files and configuration files in the config directory. The primary environment variables control application name, environment mode, debug settings, URL, and timezone. Database, cache, session, and mail configurations are also environment-specific. The application supports different configuration values for development, staging, and production environments. Security-sensitive settings such as encryption keys and API credentials are stored in environment variables rather than configuration files. The configuration system allows for seamless migration between deployment environments by simply changing the .env file contents.

```mermaid
flowchart TD
A[Environment Variables] --> B[.env File]
B --> C[Configuration Files]
C --> D[app.php]
C --> E[database.php]
C --> F[filesystems.php]
C --> G[queue.php]
C --> H[mail.php]
C --> I[session.php]
D --> J[Application Settings]
E --> K[Database Connection]
F --> L[File Storage]
G --> M[Queue Processing]
H --> N[Email Services]
I --> O[Session Management]
```

**Diagram sources**
- [app.php](file://config/app.php#L0-L192)
- [database.php](file://config/database.php#L0-L173)
- [filesystems.php](file://config/filesystems.php#L0-L84)
- [queue.php](file://config/queue.php#L0-L111)
- [mail.php](file://config/mail.php#L0-L123)
- [session.php](file://config/session.php#L0-L217)

**Section sources**
- [app.php](file://config/app.php#L0-L192)
- [database.php](file://config/database.php#L0-L173)
- [filesystems.php](file://config/filesystems.php#L0-L84)
- [queue.php](file://config/queue.php#L0-L111)
- [mail.php](file://config/mail.php#L0-L123)
- [services.php](file://config/services.php#L0-L51)
- [session.php](file://config/session.php#L0-L217)
- [cache.php](file://config/cache.php#L0-L111)
- [sanctum.php](file://config/sanctum.php#L0-L67)

## Database Configuration
The database configuration in ERPGo SaaS is managed through the config/database.php file and corresponding environment variables. The application supports multiple database systems including MySQL, PostgreSQL, and SQLite. The default database connection is specified by the DB_CONNECTION environment variable, with fallback to 'mysql' if not set. Each database driver has specific configuration options including host, port, database name, username, password, and charset settings. The configuration also includes Redis settings for cache and session storage. Migration settings are configured to track schema changes in the migrations table. The flexible database configuration allows for easy switching between database systems and supports connection to remote database servers in cloud environments.

```mermaid
classDiagram
class DatabaseConfig {
+string default
+array connections
+array migrations
+array redis
}
class MySqlConnection {
+string driver
+string host
+string port
+string database
+string username
+string password
+string charset
+string collation
}
class PostgreSqlConnection {
+string driver
+string host
+string port
+string database
+string username
+string password
+string charset
+string search_path
}
class SQLiteConnection {
+string driver
+string database
+bool foreign_key_constraints
}
DatabaseConfig --> MySqlConnection : "mysql"
DatabaseConfig --> PostgreSqlConnection : "pgsql"
DatabaseConfig --> SQLiteConnection : "sqlite"
DatabaseConfig --> RedisConfig : "redis"
```

**Diagram sources**
- [database.php](file://config/database.php#L0-L173)

**Section sources**
- [database.php](file://config/database.php#L0-L173)

## Filesystem Configuration
The filesystem configuration in ERPGo SaaS is defined in config/filesystems.php and controlled by the FILESYSTEM_DRIVER environment variable. The application supports multiple storage drivers including local storage, Amazon S3, and Wasabi. The default disk is configurable, with 'local' as the default option. The local driver stores files in the storage directory with public visibility. The S3 driver configuration includes AWS credentials, region, bucket name, and endpoint settings. The Wasabi driver provides an alternative S3-compatible storage option. Symbolic links are configured to make stored files accessible via the web interface. This flexible filesystem configuration enables deployment with different storage requirements and cost structures.

```mermaid
classDiagram
class FilesystemConfig {
+string default
+array disks
+array links
}
class LocalDisk {
+string driver
+string root
+string url
+string visibility
}
class S3Disk {
+string driver
+string key
+string secret
+string region
+string bucket
+string url
+string endpoint
}
class WasabiDisk {
+string driver
+string key
+string secret
+string region
+string bucket
+string endpoint
}
FilesystemConfig --> LocalDisk : "local"
FilesystemConfig --> S3Disk : "s3"
FilesystemConfig --> WasabiDisk : "wasabi"
```

**Diagram sources**
- [filesystems.php](file://config/filesystems.php#L0-L84)

**Section sources**
- [filesystems.php](file://config/filesystems.php#L0-L84)

## Queue Configuration
The queue system in ERPGo SaaS is configured in config/queue.php and controlled by the QUEUE_CONNECTION environment variable. The application supports multiple queue drivers including sync, database, Redis, and Amazon SQS. The sync driver processes jobs immediately in the current request, suitable for development and low-volume environments. The database driver stores jobs in the jobs table, providing persistence and retry capabilities. The Redis driver offers high-performance queue processing with Redis as the backend. The SQS driver enables integration with Amazon's managed queue service. Failed job handling is configured to store failed jobs in the failed_jobs table for analysis and retry. This flexible queue configuration supports different performance requirements and infrastructure options.

```mermaid
classDiagram
class QueueConfig {
+string default
+array connections
+array batching
+array failed
}
class SyncConnection {
+string driver
}
class DatabaseConnection {
+string driver
+string table
+string queue
+int retry_after
}
class RedisConnection {
+string driver
+string connection
+string queue
+int retry_after
}
class SQSConnection {
+string driver
+string key
+string secret
+string prefix
+string queue
+string region
}
QueueConfig --> SyncConnection : "sync"
QueueConfig --> DatabaseConnection : "database"
QueueConfig --> RedisConnection : "redis"
QueueConfig --> SQSConnection : "sqs"
```

**Diagram sources**
- [queue.php](file://config/queue.php#L0-L111)

**Section sources**
- [queue.php](file://config/queue.php#L0-L111)

## Asset Compilation Setup
ERPGo SaaS supports modern frontend asset compilation through both Vite and Laravel Mix. The Vite configuration in vite.config.js specifies the entry points for CSS and JavaScript assets, with support for hot module replacement during development. The Laravel Mix configuration in webpack.mix.js defines the compilation process for JavaScript and CSS files, including Tailwind CSS integration. Both tools compile assets to the public directory for web access. The dual compilation system provides flexibility in development workflows, allowing teams to choose their preferred build tool. Asset versioning is handled automatically to ensure browser cache invalidation when files change.

```mermaid
flowchart LR
A[Source Assets] --> B{Build Tool}
B --> C[Vite]
B --> D[Laravel Mix]
C --> E[vite.config.js]
D --> F[webpack.mix.js]
E --> G[Compiled Assets]
F --> G[Compiled Assets]
G --> H[public/ Directory]
H --> I[Web Server]
```

**Diagram sources**
- [vite.config.js](file://vite.config.js#L0-L11)
- [webpack.mix.js](file://webpack.mix.js#L0-L17)

**Section sources**
- [vite.config.js](file://vite.config.js#L0-L11)
- [webpack.mix.js](file://webpack.mix.js#L0-L17)
- [package.json](file://package.json)
- [tailwind.config.js](file://tailwind.config.js)

## Deployment Scripts and CI/CD
The deployment process for ERPGo SaaS can be automated using scripts and CI/CD pipelines. Typical deployment scripts include database migration commands, asset compilation, cache clearing, and queue worker setup. For shared hosting, deployment may involve FTP/SFTP file transfer and manual database import. VPS deployments typically use SSH access with shell scripts to automate the deployment process. Cloud platform deployments can leverage platform-specific deployment tools and containerization. CI/CD pipelines can be configured using GitHub Actions, GitLab CI, or other services to automate testing and deployment. Environment-specific configuration files and environment variables ensure smooth transitions between development, staging, and production environments.

**Section sources**
- [composer.json](file://composer.json)
- [package.json](file://package.json)
- [vite.config.js](file://vite.config.js#L0-L11)
- [webpack.mix.js](file://webpack.mix.js#L0-L17)

## Performance and Scaling Considerations
Performance and scaling requirements vary significantly between deployment options. Shared hosting environments have limited resources and are best suited for small deployments with low traffic. VPS deployments offer better performance and can be scaled vertically by upgrading server resources. Cloud platform deployments provide the highest level of scalability through horizontal scaling, load balancing, and auto-scaling groups. Database performance can be optimized through proper indexing, query optimization, and caching strategies. Queue processing should be configured based on workload requirements, with Redis or SQS recommended for high-volume environments. Caching strategies using Redis or Memcached can significantly improve application performance. The choice of filesystem driver impacts file access performance, with S3 and other cloud storage options providing high availability but potentially higher latency than local storage.

**Section sources**
- [app.php](file://config/app.php#L0-L192)
- [database.php](file://config/database.php#L0-L173)
- [filesystems.php](file://config/filesystems.php#L0-L84)
- [queue.php](file://config/queue.php#L0-L111)
- [cache.php](file://config/cache.php#L0-L111)
- [session.php](file://config/session.php#L0-L217)