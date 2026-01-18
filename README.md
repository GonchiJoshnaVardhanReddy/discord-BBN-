# 🔍 Bug Bounty Monitor Pro v3

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n Workflow">
  <img src="https://img.shields.io/badge/Discord-Notifications-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord">
  <img src="https://img.shields.io/badge/Version-3.0.0-green?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License">
</p>

<p align="center">
  <strong>An automated n8n workflow that monitors 12+ bug bounty platforms and sends real-time Discord notifications for new programs.</strong>
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Supported Platforms](#-supported-platforms)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Workflow Architecture](#-workflow-architecture)
- [How It Works](#-how-it-works)
- [Discord Notifications](#-discord-notifications)
- [Customization](#-customization)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

**Bug Bounty Monitor Pro v3** is a powerful, automated n8n workflow designed for bug bounty hunters and security researchers. It continuously monitors multiple bug bounty platforms, detects new programs as soon as they launch, and sends beautifully formatted notifications directly to your Discord channel.

Never miss a new bug bounty program again! Get ahead of the competition by being among the first to know when new programs go live.

### Why Use This?

- 🚀 **First-Mover Advantage**: Be among the first to start hunting on new programs
- ⏰ **Time Saver**: No need to manually check multiple platforms
- 📊 **Comprehensive Coverage**: Monitors 12+ platforms simultaneously
- 🔔 **Instant Alerts**: Real-time Discord notifications with rich embeds
- 🧠 **Smart Deduplication**: Only notifies you about truly new programs

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔄 **Multi-Platform Monitoring** | Fetches data from 12+ bug bounty platforms in parallel |
| 📡 **Real-Time Updates** | Runs automatically every 4 hours (configurable) |
| 🎨 **Rich Discord Embeds** | Beautiful, color-coded notifications with program details |
| 🧹 **Smart Deduplication** | Tracks seen programs to prevent duplicate notifications |
| 💾 **Persistent State** | Remembers programs across workflow executions |
| 🛡️ **Error Handling** | Continues working even if individual platforms fail |
| ⚡ **Rate Limiting** | Built-in delays to respect Discord's API limits |
| 🔧 **Easy Configuration** | Single config node for all settings |
| 📋 **Corporate Programs** | Includes major corporate bug bounty programs |
| 🔄 **Reset Capability** | Easy one-click reset to clear all stored data |

---

## 🌐 Supported Platforms

### Traditional Bug Bounty Platforms

| Platform | Data Source | Features |
|----------|-------------|----------|
| **HackerOne** | GraphQL API | Bounty ranges, scope types, launch dates |
| **Bugcrowd** | REST API | Bounty info, industry categories |
| **YesWeHack** | REST API | Bounty rewards, business units |
| **Intigriti** | GitHub Data | Scope targets, bounty ranges |
| **HackenProof** | GitHub Data | Web3/Blockchain focus |
| **Federacy** | GitHub Data | Various scope types |
| **Open Bug Bounty** | RSS Feed | Latest vulnerability disclosures |

### Web3 & Smart Contract Platforms

| Platform | Data Source | Features |
|----------|-------------|----------|
| **Immunefi** | GitHub Data | DeFi, smart contracts, crypto |
| **Code4rena** | REST API | Audit contests, prize pools |
| **Sherlock** | REST API | Security audits, DeFi protocols |
| **Hats Finance** | REST API | Smart contract vaults |

### Major Corporate Programs

| Company | Program Type |
|---------|--------------|
| **Google VRP** | Vulnerability Reward Program |
| **Meta** | Facebook, Instagram, WhatsApp |
| **Apple** | iOS, macOS, iCloud |
| **Microsoft** | Azure, Windows, Office 365 |
| **GitHub** | GitHub.com, Enterprise, Actions |
| **GitLab** | Self-Managed, Runner |
| **Amazon AWS** | Cloud Services |
| **Tesla** | Vehicle, Energy, Web |
| **Uber** | Ride, Eats, Freight |
| **PayPal** | Payments, Venmo, Braintree |

---

## 📦 Prerequisites

Before setting up this workflow, you'll need:

1. **n8n Instance** - Self-hosted or n8n Cloud
   - [n8n Cloud](https://n8n.io/cloud/) (easiest)
   - [Self-hosted via Docker](https://docs.n8n.io/hosting/installation/docker/)
   - [Self-hosted via npm](https://docs.n8n.io/hosting/installation/npm/)

2. **Discord Webhook URL**
   - A Discord server where you have permissions to create webhooks
   - [How to create a Discord Webhook](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)
   - ⚠️ **You MUST replace the default webhook URL in the workflow with your own!**

3. **Internet Connectivity**
   - The workflow needs to fetch data from external APIs

---

## 🚀 Installation

### Step 1: Import the Workflow

1. Open your n8n instance
2. Go to **Workflows** → **New Workflow**
3. Click the **⋮** menu (three dots) in the top right
4. Select **Import from File**
5. Choose `bug_bounty_monitor_v3.json`
6. Click **Import**

### Step 2: Configure Discord Webhook

1. In Discord, go to your server settings
2. Navigate to **Integrations** → **Webhooks**
3. Click **New Webhook**
4. Give it a name (e.g., "Bug Bounty Monitor")
5. Select the channel for notifications
6. Click **Copy Webhook URL**

### Step 3: Update Workflow Configuration

> ⚠️ **IMPORTANT**: You MUST replace the default webhook URL with your own Discord webhook URL!

1. In the imported workflow, find the **Config** node (yellow "Set" node)
2. Look for the `discord_webhook` parameter
3. **Delete the existing URL** and **paste YOUR webhook URL**:
   ```
   https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN
   ```
   
   **Example of what to change:**
   ```diff
   - https://discord.com/api/webhooks/1457736897924431976/5B2mDzn8Ur...  (DEFAULT - DO NOT USE)
   + https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN  (YOUR WEBHOOK)
   ```

4. Save the workflow (Ctrl+S or Cmd+S)

> 💡 **Tip**: The default webhook in the workflow is just a placeholder. Notifications will fail if you don't replace it with your own webhook URL!

### Step 4: Activate the Workflow

1. Click the **Active** toggle in the top right
2. The workflow will now run automatically every 4 hours

### Step 5: First Run

1. Click **Execute Workflow** to run manually
2. On first run, it will fetch all programs from the last 30 days
3. Subsequent runs will only notify you about new programs

---

## ⚙️ Configuration

### ⚠️ Discord Webhook Setup (Required!)

The workflow comes with a placeholder webhook URL that **will not work**. You must configure your own:

1. **Create a Discord Webhook**:
   - Open Discord → Go to your server
   - Click the ⚙️ next to your channel → **Integrations** → **Webhooks**
   - Click **New Webhook** → Name it → **Copy Webhook URL**

2. **Update the Workflow**:
   - Open the workflow in n8n
   - Double-click the **Config** node
   - Find `discord_webhook` and replace the URL with yours
   - Your URL should look like: `https://discord.com/api/webhooks/123456789/abcdefg...`

3. **Save and Activate**:
   - Save the workflow
   - Toggle the **Active** switch ON

### Config Node Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `discord_webhook` | String | - | Your Discord webhook URL (required) |
| `first_run_days` | Number | 30 | Days to look back on first run |

### Schedule Configuration

The default schedule runs **every 4 hours**. To modify:

1. Click on the **Every 4 Hours** node
2. Adjust the interval settings:
   - Hours: Run every X hours
   - Minutes: Run every X minutes
   - Cron: Use custom cron expression

**Recommended Schedules:**
- Every 4 hours (default) - Good balance
- Every 1 hour - More frequent updates
- Every 6 hours - Lighter on resources

---

## 🏗️ Workflow Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TRIGGERS                                          │
├────────────────┬───────────────────┬────────────────────────────────────────┤
│ Manual Trigger │  Schedule (4hrs)  │  Reset Trigger (One-time use)          │
└───────┬────────┴─────────┬─────────┴────────────────────────────────────────┘
        │                  │
        └────────┬─────────┘
                 ▼
        ┌────────────────┐
        │  Merge Triggers │
        └────────┬───────┘
                 ▼
        ┌────────────────┐
        │     Config     │  ◄── Discord webhook, settings
        └────────┬───────┘
                 ▼
        ┌────────────────┐
        │Check First Run │  ◄── Manages persistent state
        └────────┬───────┘
                 │
    ┌────────────┼────────────────────────────────────────────────┐
    │            │ PARALLEL FETCH (12 sources)                     │
    ▼            ▼            ▼            ▼            ▼         │
┌──────────┐┌──────────┐┌──────────┐┌──────────┐┌──────────┐      │
│HackerOne ││Bugcrowd  ││YesWeHack ││Intigriti ││HackenProof│      │
└────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘      │
     │           │           │           │           │            │
     ▼           ▼           ▼           ▼           ▼            │
┌──────────┐┌──────────┐┌──────────┐┌──────────┐┌──────────┐      │
│  Parse   ││  Parse   ││  Parse   ││  Parse   ││  Parse   │      │
└────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘      │
     └───────────┴───────────┴─────┬─────┴───────────┘            │
                                   │                              │
    + Immunefi, Federacy, Code4rena, Sherlock, Hats, OBB, Corps   │
    └─────────────────────────────────────────────────────────────┘
                 │
                 ▼
        ┌────────────────────┐
        │ Merge All Programs │  ◄── Combines 12 inputs
        └────────┬───────────┘
                 ▼
        ┌────────────────────┐
        │Deduplicate & Filter│  ◄── Tracks seen programs
        └────────┬───────────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
┌─────────────┐   ┌─────────────────┐
│ No New      │   │ Format Discord  │
│ Programs    │   │ Embed           │
└─────────────┘   └────────┬────────┘
                           ▼
                  ┌─────────────────┐
                  │ Send Discord    │
                  │ Notification    │
                  └────────┬────────┘
                           ▼
                  ┌─────────────────┐
                  │ Rate Limit Wait │  ◄── 2 second delay
                  └────────┬────────┘
                           ▼
                  ┌─────────────────┐
                  │    Complete     │
                  └─────────────────┘
```

---

## 🔧 How It Works

### 1. Trigger Phase
The workflow can be triggered in three ways:
- **Manual Trigger**: Click "Execute Workflow" for immediate run
- **Scheduled Trigger**: Automatically runs every 4 hours
- **Reset Trigger**: Clears all stored data (one-time use)

### 2. Fetch Phase
The workflow simultaneously fetches data from 12 sources:
- Direct API calls (HackerOne, Bugcrowd, YesWeHack, etc.)
- GitHub-hosted data (from [bounty-targets-data](https://github.com/arkadiyt/bounty-targets-data))
- RSS feeds (Open Bug Bounty)
- Static corporate program entries

### 3. Parse Phase
Each fetched response is parsed into a standardized format:
```javascript
{
  id: "platform:unique-identifier",
  name: "Program Name",
  platform: "Platform Name",
  url: "https://program-url.com",
  bountyMin: 100,
  bountyMax: 10000,
  bountyRange: "$100 - $10,000",
  launchDate: "2026-01-15",
  scopeSummary: "Web, API, Mobile"
}
```

### 4. Deduplication Phase
The workflow maintains persistent state using n8n's static data:
- Tracks every program ID ever seen
- Uses dual tracking (ID + normalized name) to prevent duplicates
- Automatically cleans old entries (keeps last 3000)
- Clears stale data if workflow hasn't run in 7+ days

### 5. Notification Phase
New programs are formatted into Discord embeds with:
- Color-coded by platform
- Program name as clickable link
- Bounty range information
- Launch date
- Scope summary
- Timestamp

---

## 📱 Discord Notifications

### Embed Format

Each notification includes a rich embed with:

```
┌────────────────────────────────────────┐
│ 🆕 Program Name                    [🔗] │
├────────────────────────────────────────┤
│ 🏢 Platform     💰 Bounty Range        │
│ HackerOne       $100 - $10,000         │
│                                        │
│ 📅 Launch Date                         │
│ Jan 15, 2026                           │
│                                        │
│ 🎯 Scope                               │
│ Web, API, Mobile                       │
├────────────────────────────────────────┤
│ 🔍 Bug Bounty Monitor Pro v3           │
│ Today at 12:00 PM                      │
└────────────────────────────────────────┘
```

### Platform Colors

| Platform | Color |
|----------|-------|
| HackerOne | Purple (#7B2481) |
| Bugcrowd | Orange (#F26822) |
| Intigriti | Green (#00A86B) |
| YesWeHack | Blue (#2E86AB) |
| Immunefi | Blue (#2962FF) |
| Code4rena | Dark (#1A1A1A) |
| Sherlock | Purple (#8B5CF6) |
| Hats Finance | Green (#22C55E) |
| Google VRP | Blue (#4285F4) |
| Meta | Blue (#1877F2) |
| Microsoft | Blue (#00A4EF) |
| GitHub | Dark (#24292E) |

---

## 🎨 Customization

### Adding New Platforms

1. Add a new **HTTP Request** node to fetch data
2. Add a corresponding **Code** node to parse the response
3. Connect the parse node to **Merge All Programs**
4. Update the merge node's `numberInputs` parameter

### Modifying Discord Embed

Edit the **Format Discord Embed** node to customize:
- Add/remove fields
- Change colors
- Modify formatting
- Add custom footers

### Changing Schedule

1. Click the **Every 4 Hours** node
2. Modify the interval settings:
   ```json
   {
     "field": "hours",
     "hoursInterval": 2  // Change to desired interval
   }
   ```

### Filtering Programs

Add conditions in the **Deduplicate & Filter** node:
- Filter by minimum bounty amount
- Filter by specific platforms
- Filter by scope types

Example filter for high-value programs only:
```javascript
// Add after line: if (item.json.skip)
if (item.json.bountyMax && item.json.bountyMax < 1000) {
  continue; // Skip low-bounty programs
}
```

---

## 🔍 Troubleshooting

### Common Issues

#### 1. No Discord Notifications

**Problem**: Workflow runs but no messages appear in Discord

**Solutions**:
- ⚠️ **Most common issue**: You forgot to replace the default webhook URL with your own!
  - Open the **Config** node and update `discord_webhook` with YOUR webhook URL
- Verify your webhook URL is correct and hasn't been deleted
- Check Discord channel permissions (webhook needs "Send Messages" permission)
- Test your webhook manually using curl or Postman
- Look at n8n execution logs for errors (click on the failed node)

#### 2. Duplicate Notifications

**Problem**: Same programs keep getting notified

**Solutions**:
- Check if static data is being persisted
- Verify workflow isn't being reset accidentally
- Check for ID format mismatches

#### 3. Platform Fetch Failures

**Problem**: Some platforms show errors

**Solutions**:
- Check if the platform API is available
- Verify the API endpoint hasn't changed
- Check for rate limiting
- All fetch nodes have `continueOnFail: true` so failures won't stop the workflow

#### 4. Too Many Notifications on First Run

**Problem**: Hundreds of notifications on first execution

**Solutions**:
- This is expected behavior on first run
- Reduce `first_run_days` in Config
- Or: Run during off-hours
- Subsequent runs will only show new programs

### Reset the Workflow State

If you need to start fresh:

1. Activate the **Reset Trigger (Run Once)** node
2. Execute that trigger manually
3. This clears all stored program data
4. Next run will treat all programs as new

---

## ❓ FAQ

### Q: How many API calls does this make?

**A**: Each run makes approximately 12 API calls (one per platform) plus 1 webhook call per new program found.

### Q: Will this work with n8n Cloud?

**A**: Yes! This workflow is fully compatible with n8n Cloud. Just import the JSON file and configure your Discord webhook.

### Q: Can I add Telegram notifications instead of Discord?

**A**: Yes! Replace the Discord HTTP Request nodes with Telegram Bot API calls. The data format would need adjustment.

### Q: Does this require any API keys?

**A**: No! All data sources used are public APIs or public GitHub data that don't require authentication.

### Q: How much memory does this use?

**A**: The workflow stores seen program IDs in static data. It automatically cleans up after 3000 entries, keeping memory usage minimal.

### Q: Can I run this more frequently than every 4 hours?

**A**: Yes, but be mindful of:
- API rate limits on source platforms
- Discord webhook rate limits (30 requests per minute)
- Resource usage on your n8n instance

### Q: What happens if n8n restarts?

**A**: Static data is persisted, so the workflow will resume normally without re-notifying for previously seen programs.

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Ideas for Contributions

- [ ] Add more bug bounty platforms
- [ ] Create Slack notification support
- [ ] Add Telegram bot integration
- [ ] Create web dashboard for monitoring
- [ ] Add email notification option
- [ ] Create mobile app notifications
- [ ] Add program filtering by bounty amount
- [ ] Add keyword-based filtering

---

## 📄 License

This project is licensed under the MIT License - see below for details:

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Acknowledgments

- [n8n](https://n8n.io/) - The workflow automation platform
- [bounty-targets-data](https://github.com/arkadiyt/bounty-targets-data) - For aggregated platform data
- All the bug bounty platforms for their public APIs
- The bug bounty community for inspiration

---

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Troubleshooting](#-troubleshooting) section
2. Review the [FAQ](#-faq)
3. Open an issue on GitHub
4. Join the [n8n Community](https://community.n8n.io/)

---

<p align="center">
  <strong>Happy Hunting! 🎯🔐</strong>
</p>

<p align="center">
  Made with ❤️ for the Bug Bounty Community
</p>
