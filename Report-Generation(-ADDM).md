# ADDM (Automatic Database Diagnostic Monitor)

ADDM automatically analyzes AWR data and identifies performance problems.

It provides recommendations to fix the issues.

## Purpose

ADDM helps DBAs:

Identify root causes of performance problems

Detect resource bottlenecks

Provide tuning recommendations

## How ADDM Works

ADDM analyzes two consecutive AWR snapshots.

It identifies problems such as:

CPU bottlenecks

High I/O usage

SQL performance issues

Lock contention

Memory problems

ADDM generates recommendations.

Examples of ADDM Recommendations

Tune specific SQL statements

Increase memory

Reduce I/O contention

Fix locking issues

## How to genarate ADDM report 
go to the location /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin

## Login to the database

## Run the ADDM script

<img width="473" height="182" alt="image" src="https://github.com/user-attachments/assets/b9a6c0dc-15ed-44c4-9505-f00bda813a04" />

## Choose the report format

## Choose the Begin and End Snapshot IDs

<img width="673" height="337" alt="image" src="https://github.com/user-attachments/assets/1ba24da3-d9c3-452d-8578-ec38bd0eff42" />


## Specify the Report Name (name the file or get pass enter it will choose default file name)
<img width="678" height="183" alt="image" src="https://github.com/user-attachments/assets/ffb7ab82-29f7-4464-a20d-0395b4c4be9e" />


## Report

<img width="802" height="748" alt="image" src="https://github.com/user-attachments/assets/d0ddbd38-2b8f-4081-9614-e326659b8099" />


