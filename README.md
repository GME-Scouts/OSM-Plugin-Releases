# OSM Connect for WordPress

**OSM Connect** shows your section's Online Scout Manager (OSM) programme and events on your WordPress website, so parents and visitors can see what's coming up without needing an OSM login.

This repository holds the **released versions** of the plugin and its **user guide**.

## What it does

- **Upcoming meetings:** the next meetings from your programme.
- **Upcoming events:** events and camps, with dates and cost.
- **Calendar:** a month view of meetings and events that also works on phones.

Each one is a WordPress block, or a shortcode (`[osm_meetings]`, `[osm_events]`, `[osm_calendar]`) for themes and page builders that don't use blocks.

- **Read only:** it can never change anything in OSM.
- **Private by design:** it only copies parent-facing details. Leader notes, attendance and member details are never copied, and times, locations and notes for parents stay off the public site unless you switch them on.
- **Fast:** data is synced on a schedule and stored on your site, so visitors never cause requests to OSM.

## Download and install

You need WordPress 6.4 or newer, PHP 7.4 or newer, a site served over HTTPS, and an OSM account with Programme and Events permission for your section. Each website connects to one OSM group, through its own OSM application (the Usage page and user guide show how to create it).

1. Go to the **[latest release](../../releases/latest)** and download `osm-connect-x.y.z.zip`. Don't unzip it.
2. In WordPress, go to **Plugins › Add New Plugin › Upload Plugin**, choose the zip and click **Install Now**.
3. Click **Activate**, then open the new **OSM** menu and follow the steps on the **Usage** page.

**To update**, download the newer zip and upload it the same way. WordPress will offer to replace the installed version, and your settings are kept.

## User guide

Read the **[user guide](USER-GUIDE.md)** for connecting OSM, choosing sections, adding and styling the widgets, privacy and troubleshooting.

## Help and feedback

Please [open an issue](../../issues) in this repository with your WordPress version, the plugin version and what you saw.

## Credits

Developed by **James Cockfield**, Digital Services Team, **Greater Manchester East County Scouts**.

Licensed under GPL-2.0-or-later. OSM Connect is an independent plugin and is not made or endorsed by Online Scout Manager.
