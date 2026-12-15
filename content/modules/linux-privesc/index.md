---
title: 21 · Linux Privilege Escalation
---

You land on a Linux host as a low-privileged user. This module is the path from that user to root: enumerate the system methodically, then abuse whatever is misconfigured — PATH, sudo, SUID, capabilities, cron, containers, shared libraries, the kernel. Enumeration is most of the work; the exploit is usually short once you know what is wrong.

## Quick Reference

- [[00. Cheatsheet & Checklist|📋 Cheatsheet & Checklist]] — the enumeration + escalation command dump

## Sections

- [[01. Information Gathering|Information Gathering]] — staged enumeration: fundamentals, environment, services, credential hunting
- [[02. Environment-Based Privilege Escalation|Environment-Based]] — PATH abuse, wildcard abuse, escaping restricted shells
- [[03. Permission-Based Privilege Escalation|Permission-Based]] — SUID/SGID, sudo rights, privileged groups, capabilities
- [[04. Service-Based Privilege Escalation|Service-Based]] — vulnerable services, cron, containers (LXC/Docker/K8s), logrotate, NFS, tmux
- [[05. Internals-Based Privilege Escalation|Internals-Based]] — kernel exploits, shared-library & Python-library hijacking, LD_PRELOAD
- [[06. Recent 0-days|Recent 0-days]] — Sudo (CVE-2021-3156, CVE-2019-14287), PwnKit (CVE-2021-4034)
