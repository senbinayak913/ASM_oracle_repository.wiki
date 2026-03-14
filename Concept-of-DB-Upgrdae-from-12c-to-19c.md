# What is Database Upgrade?

A Database Upgrade is the process of moving an Oracle database from an older version to a newer version while keeping the existing data, schema, and database objects intact.

Example:

## Oracle 12c → Oracle 19c

The upgrade improves performance, security, and new feature support.

## Why Upgrade from 12c to 19c?

Organizations upgrade databases to:

Get long-term support

Improve database performance

Apply latest security features

Use new Oracle features

Fix bugs present in older versions

Oracle 19c is a Long Term Support (LTS) release.

## Types of Database Upgrade
1. In-place Upgrade

The existing database is upgraded using a new Oracle Home on the same server.

Database files remain the same

Only software version changes

### Out-of-place Upgrade

A new Oracle Home is installed and the database is upgraded to the new home.

Benefits:

Safer

Easy rollback

Minimal risk

This is the recommended method by Oracle.

### Upgrade Methods

There are three common methods:

1. DBUA (Database Upgrade Assistant)

A graphical tool provided by Oracle.

Features:

Automatic upgrade

Performs prechecks

Generates upgrade logs

Simplifies upgrade process

Best for beginners.

2. Manual Upgrade (Command Line)

Upgrade is done manually using scripts autoupgrade utility.

Main scripts:

preupgrade.jar

dbupgrade

Used mostly by experienced DBAs.

3. Data Pump Migration

Used when:

Moving database to a new server

Changing OS platform

Major structural changes required

Steps include:

Export from old database

Import into new database

## Pre-Upgrade Checks

Before upgrading the database, DBAs must verify several conditions.

Important checks include:

Check current database version

Verify database compatibility

Check invalid objects

Verify tablespace space

Check obsolete parameters

Backup the database

Oracle provides a pre-upgrade tool to identify issues before upgrading.

## Upgrade Process (Concept)

The upgrade process usually follows these phases:

1. Pre-upgrade Phase

Tasks performed before upgrade:

Run pre-upgrade checks

Fix errors

Take full database backup

2. Upgrade Phase

In this phase:

Database dictionary is upgraded

System objects are updated

Internal structures are modified

Oracle scripts update the data dictionary to match the new version.

3. Post-upgrade Phase

After upgrade, DBAs must perform:

Recompile invalid objects

Run statistics gathering

Verify database functionality

Check application compatibility

## Important Upgrade Components
Data Dictionary Upgrade

System tables are updated to support new features.

Time Zone Upgrade

Time zone files may need to be updated.

Optimizer Statistics

Statistics may be regenerated after upgrade.

## Risks During Upgrade

Possible issues during upgrade:

Application compatibility problems

Invalid objects

Parameter incompatibility

Performance changes

Proper testing in staging environment is recommended before production upgrade.

## Advantages of Upgrading to 19c

Oracle 19c provides:

Long-term support

Automatic indexing

Improved optimizer

Better security features

Improved performance

Stability improvements