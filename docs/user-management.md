# Linux User and Group Management

## Objective
Practice Linux user creation, sudo access, group management
and shared directory permissions.

## Users Created
- sysadmin

## Groups Created
- sudo
- support

## User Permissions
- Added sysadmin to sudo group.
- Added sysadmin to support group.
- Verified sudo access using sudo -l.

## Shared Directory
- Directory: /opt/support
- Owner: root
- Group: support
- Directory permission: 2770

## File Permission
- File: /opt/support/test.txt
- Owner: sysadmin
- Group: support
- File permission: 660

## Verification
- Verified user with id command.
- Verified group membership with groups command.
- Verified sudo access using sudo whoami.
- Verified shared file access.

## Environment
- Ubuntu 26.04 LTS
- WSL2
