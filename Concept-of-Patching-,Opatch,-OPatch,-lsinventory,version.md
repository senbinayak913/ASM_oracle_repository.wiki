# Patching (Concept)

Patching is the process of applying updates or fixes to Oracle software after it has been installed.

These updates are released by Oracle to:

Fix software bugs

Improve performance

Resolve security vulnerabilities

Improve database stability

Patches are usually downloaded from Oracle Support (MOS) and applied to the Oracle Home.

## 2. Types of Oracle Patches
Release Update (RU)

A Release Update is a quarterly patch that contains:

Security fixes

Bug fixes

Performance improvements

Example: Oracle 19.3 → 19.18

Release Update Revision (RUR)

RUR contains:

Security fixes

Critical bug fixes

But does not include new functionality.

One-Off Patch

A One-Off Patch fixes a specific issue or bug in the database.

Example: Fixing a particular ORA error.

## 3.OPatch

OPatch is a command-line utility provided by Oracle to manage patches in the Oracle software installation.

It is used to:

Apply patches

Roll back patches

Check patch conflicts

Verify installed patches

OPatch works at the Oracle Home level, meaning it modifies Oracle binary files.

4. OPatch Version

The OPatch version indicates the version of the OPatch utility installed in the Oracle Home.

Each Oracle version requires a compatible OPatch version to apply patches successfully.

Checking the OPatch version ensures that the patching tool is up to date before applying any patch.

## 5. lsinventory

lsinventory is an OPatch command used to display information about the installed Oracle products and patches in the Oracle Home.

It provides details such as:

Installed Oracle software

Applied patches

Patch IDs

Patch installation date

Oracle Home location

This command helps DBAs verify which patches are currently installed.

## 6. Database Version

The database version identifies the specific release of the Oracle database software.

It helps determine:

Compatibility with applications

Required patches

Support status

Example:

Oracle Database 19c Enterprise Edition Release 19.0.0.0.0
Version 19.3.0.0.0

The version number usually contains:

Major release

Maintenance release

Patch level