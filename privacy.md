---
layout: default
permalink: /privacy/
title: Privacy
description: What MacServ and MacServ Mini do with your data.
---

# Privacy

*Last updated 20 December 2026.*

**MacServ and MacServ Mini don't collect your data.** They have no accounts, no analytics, no advertising and no tracking, and they send nothing about you or your Mac to the people who make them. Everything you set up stays on your Mac.

## What stays on your Mac

Your websites, settings, passwords, certificates, logs and databases are kept on your Mac, in MacServ's own folders (for MacServ Mini, inside the app's sandbox container). Passwords for websites are stored as a scrambled form (a hash). Other passwords, such as one for Caching (Valkey), are kept in files only your account can read. We never see any of it.

## What the apps connect to

- **Your own network.** The apps serve the websites you create. Who can reach them depends on the settings you choose: this Mac only, or your local network, or the internet if you set that up yourself. Visitors' requests go to your Mac, and the access logs you can turn on are kept on your Mac too.
- **MacServ (not Mini) checks GitHub for updates and community app profiles.** To do so it makes ordinary web requests to GitHub, which, like any website, can see your IP address. MacServ Mini doesn't check for updates (the App Store does).
- **Software you choose to install.** MacServ installs servers from Homebrew and app images from public registries when you ask it to. Those services have their own privacy policies.
- **MacServ Mini connects to nothing of ours.** It only talks to your own Mac and network.

## Notifications and permissions

If you allow it, the apps show notifications on your Mac about your own services (for example a website stopped). Nothing is sent anywhere. The apps ask for access to a folder only when you choose one for a website.

## Children

The apps aren't aimed at children and collect no information from anyone.

## Changes and questions

If this policy changes, the date above changes with it. Questions or concerns: please [open an issue](https://github.com/MacOServe/macserv/issues) on GitHub.
