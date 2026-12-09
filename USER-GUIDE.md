# OSM Connect user guide

OSM Connect copies your section's programme and events from Online Scout Manager (OSM) to your WordPress site. You can then show them to parents and visitors without anyone needing an OSM login.

It is **read only**. It can never change anything in OSM, and it only copies parent-facing details.

Developed by **James Cockfield**, Digital Services Team, **Greater Manchester East County Scouts**.

---

## Contents

1. [What you need](#1-what-you-need)
2. [Install the plugin](#2-install-the-plugin)
3. [Connect to OSM](#3-connect-to-osm)
4. [Choose sections and how often to sync](#4-choose-sections-and-how-often-to-sync)
5. [Show meetings and events on your site](#5-show-meetings-and-events-on-your-site)
6. [Styling the widgets](#6-styling-the-widgets)
7. [Privacy and what is stored](#7-privacy-and-what-is-stored)
8. [Updating, deactivating and removing](#8-updating-deactivating-and-removing)
9. [Troubleshooting](#9-troubleshooting)
10. [Credits and licence](#10-credits-and-licence)

---

## 1. What you need

- A WordPress site running **WordPress 6.4 or newer** and **PHP 7.4 or newer**, served over **HTTPS** (OSM only accepts `https://` redirect URLs).
- An **administrator** login for that site.
- An **OSM account** with **Programme** and **Events** permission for each section you want to show. OSM hides any section where your account is missing one of these.

## 2. Install the plugin

1. Download the latest `osm-connect-x.y.z.zip` from the [Releases page](https://github.com/GME-Scouts/OSM-Plugin-Releases/releases). Don't unzip it.
2. In WordPress, go to **Plugins › Add New Plugin › Upload Plugin**.
3. Choose the zip, click **Install Now**, then **Activate**.

A new **OSM** menu appears in the admin sidebar. It has three pages:

| Page | What it is for |
| --- | --- |
| **Connection** | Your OSM application keys and logging in to OSM |
| **Sections & Sync** | Choosing sections, sync schedule, sync status and a preview of the data |
| **Usage** | A built-in version of this guide, with a setup checklist |

## 3. Connect to OSM

### 3.1 Create an application in OSM

Each website needs its **own OSM application**, with its own Client ID and Client Secret. Don't reuse an application made for another site.

1. In WordPress, open **OSM › Connection** and copy the **Redirect URL** shown there. It must start with `https://`. If the site is not using HTTPS yet, the Connection page also shows a yellow warning: switch the site to HTTPS first (your host can set up the certificate), then reload the page.
2. In OSM, go to **Settings › My Account Details › Developer Tools** and create an application for this website.
3. Paste the Redirect URL into the application's **Redirect URL** field exactly as shown.
4. Copy the application's **Client ID** and **Client Secret**.

### 3.2 Save the keys in WordPress

1. Back on **OSM › Connection**, paste the Client ID and Client Secret.
2. Click **Save settings**.

The secret is stored encrypted and is never shown again. If you leave the secret box blank later, the saved one is kept.

### 3.3 Log in

1. Click **Log in with OSM**.
2. Sign in on the OSM website and approve access.
3. You return to WordPress with the message "Connected to OSM".

The Connection page then shows the OSM user, the token status, the granted permissions and the sections the app can access. Your OSM password is never seen by your website, because the login uses OAuth 2.0 with PKCE.

> **Recommended:** add a dedicated encryption key to `wp-config.php`:
>
> ```php
> define( 'OSM_CONNECT_ENCRYPTION_KEY', 'at-least-32-random-characters-here' );
> ```
>
> If you add it after connecting, re-enter the client secret and log in again.

## 4. Choose sections and how often to sync

Open **OSM › Sections & Sync**.

1. **Choose one group**, then tick the sections whose programme and events should appear on the site. Each site syncs one OSM group.
2. **Update from OSM** sets how often the site fetches new data: once a day (the default), once a week or once a month.
3. **Also copy the past 12 months** (optional) lets visitors browse back through the calendar to see what the section has done. It uses a few more OSM requests per sync.
4. Click **Save sections**. Newly ticked sections are synced straight away.

Each sync fetches the meetings and events of the **current and upcoming terms** for every chosen section.

Below the section list you'll find:

- **Sync status:** the last sync, the last successful sync, the next scheduled sync, OSM requests used, and counts per section. Press **Sync now** at any time to update straight away.
- **Preview of synced data:** the next meetings, the next events and, if turned on, recent past events. This is the copy stored on your site that the widgets read. It includes times and locations, which the widgets only show if you switch them on.

Unticking a section, or switching group, deletes that section's stored copy from your site. Nothing is changed in OSM.

## 5. Show meetings and events on your site

There are three widgets. Each is available as a **block** for the WordPress editor and as a **shortcode** for themes or page builders that don't use blocks.

| Widget | What it shows | Shortcode |
| --- | --- | --- |
| **OSM upcoming meetings** | The next meetings: date and title, and optionally times, location and notes for parents | `[osm_meetings]` |
| **OSM upcoming events** | The next events and camps: dates (including multi-day) and cost, and optionally times and location | `[osm_events]` |
| **OSM calendar** | A month view of meetings and events, with buttons to go up to 12 months back or forward and a Today button. Hover over or tap an item to see its date, section and event cost. On phones it becomes a list of days that have something on. | `[osm_calendar]` |

When a list widget shows more than one section, each item also shows its section name.

### 5.1 Adding a block

1. Open the page or post. You can also use a template in **Appearance › Editor** or a widget area in **Appearance › Widgets**.
2. Click **+**, search for **OSM** and pick a block.
3. In the block settings sidebar, under **Settings**:
   - add a **heading**
   - choose **how many items** to show (lists only, up to 20; a shortcode allows up to 50)
   - turn **times**, **location**, **notes for parents** or **cost** on or off
   - if more than one section is synced, tick the **sections** to show. Leave all unticked to show every section.
   - for the calendar, choose whether to show **meetings, events or both**, and whether it is **wider than the text**
4. Optionally open the **Accent colour** panel, below Settings, to pick the colour of the date badges and highlights.
5. Save. The preview in the editor is exactly what visitors will see.

> **Times, location and notes for parents are off by default.** Anyone visiting your site can see them, and together they say where children will be and when. Put your regular meeting times on a separate page you write yourselves (for example a "Join us" page), and only switch these on if you are happy for that information to be public.

### 5.2 Using a shortcode

Paste a shortcode into a Shortcode block, a text widget or your page builder. Every option is optional.

| Option | Used by | Default | What it does |
| --- | --- | --- | --- |
| `limit="5"` | meetings, events | `5` | How many items to list (1 to 50) |
| `heading="..."` | all | none | A heading above the widget |
| `sections="12345,67890"` | all | all synced | Only these section IDs (shown on Sections & Sync) |
| `show_times="yes"` | all | `no` | Show start and end times |
| `show_location="yes"` | all | `no` | Show the location |
| `show_notes="yes"` | meetings, calendar | `no` | Show notes for parents |
| `show_cost="no"` | events, calendar | `yes` | Hide event costs |
| `show="meetings"` | calendar | `both` | `both`, `meetings` or `events` |
| `wide="no"` | calendar | `yes` | Keep the calendar inside the text column instead of widening to about 1100px |
| `section_colours="no"` | all | `yes` | Use one accent colour instead of section colours |
| `accent="#7413dc"` | all | theme | Accent colour (hex) |
| `background="#ffffff"` | all | theme | Background colour (hex) |
| `text="#003982"` | all | theme | Text colour (hex) |

Examples:

```text
[osm_meetings limit="3" heading="Coming up at Cubs"]
[osm_events show_location="yes" sections="12345"]
[osm_calendar show="events" section_colours="no" accent="#7413dc"]
```

## 6. Styling the widgets

- **Block styles:** under **Styles** in the block sidebar you can change the text, background and link colours, the font size and the spacing.
- **Accent colour:** the **Accent colour** panel in the block's Settings tab (or `accent="#..."` in a shortcode) sets the colour of the date badges, today's date and highlights. Text on it switches between black and white automatically so it stays readable.
- **Colour by section** (on by default) gives each section its official Scouts colour: Squirrels red, Beavers blue, Cubs green, Scouts green, Explorers navy and Network black. In the calendar, meetings are tinted and events are filled in, with a key underneath. In the lists, a custom accent colour overrides the section colours.
- **Width:** many themes keep page text in a narrow column, which is too tight for a month view, so the calendar spreads out to about 1100px on large screens ("Wider than the text", on by default). If it sits inside a column, group or sidebar, switch that off in the block settings (or use `wide="no"`). For edge-to-edge, choose **Full width** from the block toolbar's alignment button, if your theme supports it.
- **Theme CSS:** for deeper styling, a theme can override these CSS variables on `.osm-widget`:
  `--osm-accent`, `--osm-accent-text`, `--osm-event`, `--osm-line`, `--osm-radius`.

## 7. Privacy and what is stored

- **Copied:** meeting titles, dates, times, location and notes for parents; event names, dates, times, location and cost.
- **Hidden by default:** times, location and notes for parents are stored but never shown on the site unless you switch them on for a widget. This is a safeguarding choice: public pages should not say where children will be and when.
- **Never copied:** leader notes, attendance and any member details. They can never appear on your site.
- **Your OSM login details:** the name and email of the OSM user who connected are stored encrypted and shown only to administrators on the Connection page.
- **Read only:** the plugin only asks OSM for read access to Programme and Events.
- **No visitor traffic to OSM:** widgets read the copy stored on your site. Pages stay fast, visitors never cause requests to OSM, and the last good data keeps showing if OSM is down.
- **Admin only:** only administrators can see the Connection and Sections & Sync pages. People who can edit the site design can also read the Usage page.
- **Encrypted secrets:** the client secret and OSM tokens are stored encrypted.

## 8. Updating, deactivating and removing

- **Updating:** download the newer zip from Releases and upload it through **Plugins › Add New Plugin › Upload Plugin**. WordPress offers to replace the current version, and your settings and data are kept.
- **Deactivating** stops syncing. Your settings and stored data are kept.
- **Deleting** the plugin from the Plugins screen removes all its settings, tokens and stored OSM data from your site (from every site, on a multisite network). Nothing in OSM is affected.

## 9. Troubleshooting

| Problem | What to do |
| --- | --- |
| **A section I expected is missing** | OSM only lists sections where your account has both Programme and Events permission. Ask your group to grant it, then press **Refresh list** on Sections & Sync. |
| **"Not connected" or "connect again"** | The OSM login expired or was revoked. Open **Connection** and click **Log in with OSM** again. Your section choices are kept. |
| **"The client ID changed, so you have been disconnected"** | This is expected after changing keys. Log in again. |
| **OSM shows an error instead of the login page** | Check that the application's Redirect URL in OSM matches the one on **Connection** exactly, starts with `https://`, and that the Client ID belongs to the application made for this site. |
| **"This site is not using HTTPS"** warning on Connection | OSM only accepts `https://` Redirect URLs, so logging in would fail. Ask your host to set up HTTPS, make sure the WordPress Address and Site Address under **Settings › General** start with `https://`, then reload **Connection** and copy the new Redirect URL into your OSM application. |
| **Widgets say "nothing at the moment"** | No sync has run yet, or there are no upcoming items. Check **Sections & Sync**. Editors also see a short yellow note explaining the problem, which visitors never see. |
| **Rate limit messages** | OSM limits requests per hour. The plugin stays well below the limit, pauses itself when needed and carries on later automatically. |
| **"OSM has blocked this application"** | All requests stop at once, because continuing can make a block permanent. Contact OSM support. Only once they confirm the block is lifted, clear the flag on the **Connection** page. |
| **Sync fails** | The existing data is kept and the plugin retries automatically after 15 minutes, 30 minutes, 1 hour and 3 hours. A warning appears across the admin area if it keeps failing. |
| **Scheduled syncs never run** | WordPress runs scheduled tasks when someone visits the site, so a quiet or local site may be delayed. **Sync now** always works. If `DISABLE_WP_CRON` is set, make sure a real server cron calls `wp-cron.php`. |
| **"The saved OSM secret or login can no longer be decrypted"** | The site was moved or copied, or its security keys (salts) or `OSM_CONNECT_ENCRYPTION_KEY` changed. Re-enter the client secret on **Connection**, save, and log in with OSM again. Your section choices are kept. |
| **"OSM Connect needs PHP ... / WordPress ..."** | The plugin stays switched off on servers it can't run on, rather than breaking the site. Ask your host to upgrade PHP, or update WordPress. |
| **Changes in OSM aren't showing** | Changes appear after the next sync. Press **Sync now** to update straight away. |

## 10. Credits and licence

- **Author:** James Cockfield
- **Developed for:** Greater Manchester East County Scouts
- **Team:** Digital Services Team
- **Licence:** GPL-2.0-or-later

OSM Connect is an independent plugin and is not made or endorsed by Online Scout Manager.
