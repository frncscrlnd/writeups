---
layout: default
title: CrossWindSystems
description: Walkthorugh/Writeup for a Web App penetration test of CrossWindSystems.com, a deliberately vulnerable web app from Just Hacking Training
permalink: /crosswindsystems/
---

# [CrossWind Systems](https://crosswindsystems.com/)<!-- omit in toc -->

CrossWind Systems is a fictitious company created for [JustHackingTraining](https://www.justhacking.com/)’s web app courses. Their web app is deliberately vulnerable and avalable for training purposes.

Since there's two vulnerable web apps belonging to this project (rosswindsystems.com and shop.crosswindsystems.com), we'll separate the findings based on their scope.

## crosswindsystems.com

### Information disclosure

There's multiple instances of information disclosure:

`/`

Lines 56-61:

```html
      <!-- Hero Section -->
      <!-- TODO: Remove these development notes before production deployment -->
      <!-- Database backup scheduled: Every day at 3:00 AM EST -->
      <!-- Admin credentials temporary: admin / TempPass2025! (Change before launch!) -->
      <!-- Internal API endpoint: http://api.crosswind.local:8080/v1/ -->
      <!-- INFO05_HERO_COMMENT_LEAKED -->
```

Lines 212-218:

```html
      <!-- Contact Section -->
      <!--
      Form submission endpoint: /api/v1/contact
      POST request required with JSON body
      Rate limit: 10 requests per minute per IP
      INFO05_CONTACT_COMMENT_LEAKED
      -->
```

`/api/health`

```
HTTP/2 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Mon, 10 Aug 2026 15:45:02 GMT
Content-Type: application/json
Content-Length: 123
X-Debug-Token: INFO05_RESPONSE_HEADER_LEAKED
```

`/data`

`/router-config.txt`

```
# CrossWind Systems - Router Configuration Backup
# DO NOT SHARE - INTERNAL USE ONLY
# Last Updated: 2025-01-15
# Device: Cisco ASA 5506-X
# Location: Primary Data Center - Rack 3A

[Network Configuration]
Internal Network: 172.18.0.0/16
Gateway: 172.18.0.1
DNS Servers: 8.8.8.8, 8.8.4.4

[Service Endpoints]
Database Server: crosswind-db (172.18.0.2:3306)
Admin Panel: crosswind-admin (172.18.0.3:5000) - Public Port: 9000
API Service: crosswind-api (172.18.0.4:8080) - Public Port: 8080
Web Server: crosswind-web (172.18.0.5:5000) - Public Port: 8001

[Access Credentials]
Router Admin User: admin
Router Admin Pass: RouterPass2024!
SNMP Community String: crosswind_private
Enable Password: EnableSecret123!

[Firewall Rules]
Allow: TCP 8001 (Web)
Allow: TCP 9000 (Admin - SHOULD BE INTERNAL ONLY!)
Allow: TCP 8080 (API - SHOULD BE INTERNAL ONLY!)
Allow: TCP 3306 (MySQL - EXPOSED!)

[VPN Configuration]
VPN Endpoint: vpn.crosswind.local
Pre-Shared Key: VPN_PSK_CrossWind_2024
VPN Pool: 192.168.100.0/24

[Backup Information]
Backup Server: backup.internal.crosswind.local
Backup Schedule: Daily at 03:00 AM EST
Backup Retention: 30 days

# WARNING: This file should not be publicly accessible!
# TODO: Move to secure configuration management system

# INFO01_ROUTER_CONFIG_EXPOSED
```

`/clue.txt`

```
CrossWind Systems - Information Disclosure

Congratulations! You found the clue file through reconnaissance.

===========================================
NEXT STEPS:
===========================================

You've discovered sensitive router configuration and this clue file.
But there's more...

The /archive/ directory contains old backup files from our migration:
- app.py.bak - Old application source code
- db_backup.sql - Database backup with user data
- .git/ - Version control history (may contain secrets)

These files were supposed to be removed but were left accessible.

Also, check the images on the website - they might contain 
metadata that reveals more than intended.

===========================================
RECONNAISSANCE TIPS:
===========================================

1. Always check robots.txt for site structure
2. View page source for HTML comments
3. Examine HTTP headers for server information
4. Extract EXIF data from images
5. Enumerate services on non-standard ports
6. Check for exposed backup files and git repos

# INFO01_CLUE_FILE_DISCOVERED

Good luck with your security assessment!
```