# Intro

## Linux distribution

SebuntAI's infrastructure is developed and configured on **Ubuntu Server 24.04.5 LTS (Noble Numbat)**, running on the x86-64 architecture.

All configuration examples, package names, filesystem paths, and setup instructions in this wiki target this distribution unless stated otherwise.

Other Ubuntu releases or Linux distributions may require adjustments.

## SELinux mode

SELinux is currently configured in **permissive mode** for policy development and testing.

In this mode, policy violations are logged but not blocked. The transition to **enforcing mode** is planned once the required policies have been implemented and validated.
