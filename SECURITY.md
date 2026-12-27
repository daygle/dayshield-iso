# Security Policy

## Supported versions

Only the current `main` branch gets security fixes. Please update before
reporting, in case the problem is already fixed.

## Reporting a vulnerability

**Please do not open a public issue, discussion or pull request for a security
problem.**

Report it privately through GitHub instead:
[Report a vulnerability](https://github.com/daygle/dayshield-iso/security/advisories/new).
Only the maintainer and the people added to the report can see it.

Please include:

- What an attacker could do, and what access they would need first
- The version or commit you tested
- Steps to reproduce it, or a small proof of concept
- The build step or boot mode affected (BIOS or UEFI)

Leave out real passwords, keys, tokens and personal data.

This is a small project, so there is no guaranteed response time. Please allow
time for a fix before sharing details publicly.

## Scope

Reports about the ISO build and boot setup are welcome, including how build inputs are
downloaded and checked. Problems in the installer belong in
[dayshield-installer-ui](https://github.com/daygle/dayshield-installer-ui), and
problems in the installed system belong in
[dayshield-rootfs](https://github.com/daygle/dayshield-rootfs).
