---
title: 20 · Attacking Common Applications
---

Every network runs the same handful of off-the-shelf apps: a CMS for the website, a CI server, a dev portal, a monitoring dashboard, a ticketing system. They ship with default creds, plugin sprawl, and admin panels that reach straight to the OS. This module is the per-application attack reference — fingerprint it, get into the admin panel, turn that panel into code execution.

## Quick Reference

- [[00. Cheatsheet & Checklist|📋 Cheatsheet & Checklist]] — every app, every command

## Sections

- [[01. Discovery & Fingerprinting|Discovery & Fingerprinting]] — finding apps, vhosts, versions; the IIS/Tomcat/misc landscape
- [[02. WordPress|WordPress]] — wpscan, user enum, plugin CVEs, theme-editor RCE
- [[03. Joomla & Drupal|Joomla & Drupal]] — version fingerprint, admin template RCE, Drupalgeddon
- [[04. Tomcat|Tomcat]] — manager brute force, WAR deploy shell, path traversal
- [[05. Jenkins|Jenkins]] — Script Console Groovy RCE, build-step abuse
- [[06. Splunk & PRTG|Splunk & PRTG]] — forwarder bundle RCE, PRTG notification command exec
- [[07. GitLab & osTicket|GitLab & osTicket]] — user enum, SSRF, osTicket SSRF/attachment abuse
- [[08. Miscellaneous Applications|Miscellaneous Applications]] — ColdFusion, IIS tilde enum, LDAP injection, mass assignment, apps connecting to services
