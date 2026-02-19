# Introduction to Patching
## What is Patching?

Patching is the process of applying software updates to fix:
* Bugs
* Security vulnerabilities
* Performance issues
* Stability problems

In Oracle Database environments, patching ensures that the database remains secure, stable, and up-to-date.

Oracle releases patches quarterly known as Release Updates (RU).

# Types of Oracle Patches

**1. Release Update (RU)** – Quarterly patch including security and functional fixes.

**2. Release Update Revision (RUR)** – Minor fixes on top of RU.

**3. One-off Patch** – Specific fix for a particular bug.

**4. Bundle Patch (BP)** – Collection of patches (older versions like 11g).

# OPatch Utility
## What is OPatch?

OPatch is a command-line utility provided by Oracle to apply and manage patches to the Oracle software.

It is located inside:

`$ORACLE_HOME/OPatch`

<img width="1012" height="78" alt="image" src="https://github.com/user-attachments/assets/9e9b0456-b0a1-4b76-9445-dd21146fd48e" />

## Purpose of OPatch

* Apply patches
* Rollback patches
* Check patch conflicts
* View installed patches
* Verify patch inventory

# Important OPatch Commands

## Check OPatch Version:

`$./opatch version`

<img width="1027" height="217" alt="image" src="https://github.com/user-attachments/assets/8a88477e-f63e-4562-b11f-579d1a4dffa1" />

## lsinventory Command:

`$./opatch lsinventory`

<img width="997" height="590" alt="image" src="https://github.com/user-attachments/assets/3d933552-a36c-4aa7-a25f-3b915eefed6d" />

## What is lsinventory?

`lsinventory` displays the list of patches currently installed in the Oracle Home.

It shows:

* Patch ID
* Patch description
* Installation date
* Oracle Home location

This command is used before and after patching to verify patch status.

# Checking Database Version

## To check the Oracle database version:

`SQL> select * from v$version;`

<img width="1627" height="265" alt="image" src="https://github.com/user-attachments/assets/d9a6abdc-1362-421c-8835-770315d4accf" />

This shows:

* Oracle Database version
* PL/SQL version
* TNS version

## Alternatively,

`$sqlplus -v`

<img width="1046" height="167" alt="image" src="https://github.com/user-attachments/assets/eb404b05-6244-4503-87b2-d2271660112b" />

This shows the SQL*Plus version.

# Importance of Patching

## Patching is important because:

* Improves database security
* Fixes critical bugs
* Enhances performance
* Ensures compliance with security standards
* Prevents production issues

In production environments, patching is first tested in UAT before applying to Production.