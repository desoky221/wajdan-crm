# 🏢 Wajdan CRM AI (Agent Flow)

A real-estate CRM where sales reps work their leads, talk to customers on WhatsApp and close deals in one place. Admins and managers get dashboards, lead distribution and live monitoring.

![Admin dashboard](images/screenshot-1.png)

<p>
  <img src="images/screenshot-2.png" width="49%" alt="Leads management">
  <img src="images/screenshot-3.png" width="49%" alt="Property inventory">
</p>

## Features
- **Leads:** routing queues, assignment, duplicate detection, follow-ups, AI lead scoring
- **AI buyer agent:** answers and qualifies customers on the company WhatsApp number (Claude API)
- **Portal integration (Aqarmap):** leads arrive automatically, ads are posted and boosted, daily hot listings
- **Property inventory:** projects, units, photos and sell-through stats
- **Real-time:** live updates over WebSockets; mobile app with over-the-air updates
- **Multi-company:** one platform, many real-estate companies
- Campaigns, ad wallet, calendar, Excel/CSV import and export, MCP server for AI tools

## My role: security & backend
- **Security hardening:** blocked SSRF / DNS rebinding on image fetches, hardened sessions and Socket.IO headers, re-checked session users against the database, ran security scans and fixed what they found, and kept dependencies patched
- Built the **Aqarmap integration:** lead-email forwarding settings, listings service, daily hot listings with a dry run and kill switch, and email alerts when the integration breaks
- Made the AI buyer agent faster and cheaper (fewer tokens per reply)
- Built **fast deploys** (upload only changed files) and mobile **OTA updates**, and got CI passing

## Tech stack
Node.js · Express · MySQL / PostgreSQL · Drizzle ORM · Socket.IO · Claude API · MCP · AWS (S3, SSM) · Expo · Docker · PM2 · Jest

> 🔒 **Source code is private** (client/team project). This page shows what was built and the result. Happy to walk through the code and architecture in an interview.
