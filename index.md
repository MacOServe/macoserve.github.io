---
layout: default
title: MacServ
---

<section class="hero" markdown="1">

# Your Mac, as a server

MacServ brings back much of macOS Server: websites, databases, file sharing, users, backups and web apps, in one Mac app. It installs and runs proven open-source servers from [Homebrew](https://brew.sh), and keeps them up to date.

[Download MacServ](https://github.com/MacOServe/macserv/releases){: .button} [Read the help]({{ '/help/' | relative_url }}){: .button .secondary}

Needs an Apple silicon Mac with macOS 15 or later (containers need macOS 26).

Or install it with Homebrew:

```sh
brew tap macoserve/tap
brew trust macoserve/tap
brew install --cask macserv
```

**This is a beta.** MacServ is signed and notarised by Apple, so it opens like any other app. When it asks, allow its helper in **System Settings › General › Login Items & Extensions**.

</section>

<img class="shot" src="{{ '/assets/screenshots/overview.png' | relative_url }}" alt="MacServ's Overview: services, alerts and this Mac at a glance">

## What it does

- **Websites:** Apache with virtual hosts, aliases, redirects, password-protected folders, WebDAV and caching. Each website's PHP can run as its own account.
- **HTTPS:** self-signed certificates, certificate requests, or Let's Encrypt with automatic renewal.
- **PHP:** several versions side by side, a version for each website, and its settings and extensions.
- **Databases:** MariaDB and PostgreSQL, with users, nightly backups and a database for each site, plus Valkey for apps' caches and queues.
- **Apps:** each with its own website. Built in: WordPress, MediaWiki, Nextcloud, Vaultwarden, Paperless-ngx, Docmost, Immich, Forgejo, SFTPGo, AdGuard Home and Jellyfin. From [community app profiles](https://github.com/MacOServe/macserv-apps#apps): Audiobookshelf, Baïkal, BentoPDF, An Otter Wiki, Beszel, Calibre-Web, Euro-Office Docs, FreshRSS, Kanboard, ONLYOFFICE Docs, OpenProject, qBittorrent, Termix and Uptime Kuma. Or import a `docker-compose.yml`. [Every app](#apps).
- **Sign-in:** one login, with an optional one-time code or passkey, in front of your apps.
- **Containers:** Linux containers with Apple's own container tool, behind websites on this Mac.
- **File sharing:** SMB shares and Time Machine destinations with macOS's own server, and sharing-only accounts and groups.
- **This Mac:** backups on a schedule, scheduled tasks, power and sleep, built-in services, and system information.
- **Monitoring:** live status, graphs and alerts, and safe updates with rollback.
- **Web dashboard:** tiles for your apps and websites, with the server's status, for any device on your network.

## Apps

Each app gets its own website on this Mac, with HTTPS when there's a certificate. MacServ sets up what it needs (a database, Valkey, folders), and gives every app the same controls: a status light, Start and Stop, Update and its log.

| App | What it is | Comes from |
|---|---|---|
| WordPress | Websites and blogs | Built in, on this Mac's PHP and MariaDB |
| MediaWiki | The wiki that runs Wikipedia | Built in, on this Mac's PHP and MariaDB |
| Nextcloud | Files, calendars and contacts | Built in, container |
| Vaultwarden | Passwords, with the Bitwarden apps | Built in, container |
| Uptime Kuma | Checks your sites and services are up | Community profile |
| Paperless-ngx | Scanned documents, searchable | Built in, container |
| Docmost | A wiki and documentation | Built in, container |
| Immich | Photos and videos from your phones | Built in, container |
| OpenProject | Project management | Community profile |
| ONLYOFFICE Docs | Office editing for Nextcloud | Community profile |
| Forgejo | Git hosting | Built in, Homebrew service |
| SFTPGo | File transfer: SFTP, FTP and the web | Built in, Homebrew service |
| AdGuard Home | Ad blocking for your whole network | Built in, on this Mac |
| Jellyfin | Films, TV and music streaming | Built in, Mac app |
| Audiobookshelf | Audiobooks and podcasts, with phone apps | Community profile |
| Baïkal | Calendars and contacts (CalDAV and CardDAV) | Community profile |
| BentoPDF | PDF tools that run in the browser | Community profile |
| An Otter Wiki | A simple Markdown wiki, with history in Git | Community profile |
| Beszel | Light server monitoring with alerts | Community profile |
| Calibre-Web | Your Calibre library in the browser and on e-readers | Community profile |
| Euro-Office Docs | Office editing for Nextcloud (an ONLYOFFICE fork) | Community profile |
| FreshRSS | A feed reader, with phone apps | Community profile |
| Kanboard | Kanban boards for projects | Community profile |
| qBittorrent | A BitTorrent client in the browser | Community profile |
| Termix | SSH terminals and file transfer in the browser | Community profile |

Community apps arrive with **Apps › Check for New Apps**. For anything else, **Import docker-compose.yml…** turns an app's compose file into a profile of your own.

## A look around

<div class="gallery">
  <figure><img src="{{ '/assets/screenshots/apps.png' | relative_url }}" alt="Apps"><figcaption>Apps: install web apps with one form each.</figcaption></figure>
  <figure><img src="{{ '/assets/screenshots/install.png' | relative_url }}" alt="Installing Docmost"><figcaption>Installing an app: an address, and MacServ does the rest.</figcaption></figure>
  <figure><img src="{{ '/assets/screenshots/web.png' | relative_url }}" alt="Web"><figcaption>Web: Apache, its websites, live figures and logs.</figcaption></figure>
  <figure><img src="{{ '/assets/screenshots/containers.png' | relative_url }}" alt="Containers"><figcaption>Containers, with Apple's own container tool.</figcaption></figure>
  <figure><img src="{{ '/assets/screenshots/file-sharing.png' | relative_url }}" alt="File Sharing"><figcaption>File Sharing: SMB shares and Time Machine destinations.</figcaption></figure>
  <figure><img src="{{ '/assets/screenshots/users.png' | relative_url }}" alt="Users and Groups"><figcaption>Users &amp; Groups: sharing-only accounts and groups.</figcaption></figure>
  <figure><img src="{{ '/assets/screenshots/backups.png' | relative_url }}" alt="Backups"><figcaption>Backups of folders on a schedule, beside Time Machine.</figcaption></figure>
  <figure><img src="{{ '/assets/screenshots/built-in.png' | relative_url }}" alt="Built-in Services"><figcaption>macOS's own services: content caching, Time Machine, Remote Login and more.</figcaption></figure>
</div>

## How it works

MacServ is a native SwiftUI app with a small privileged helper, which it registers with macOS and which only changes what MacServ made. Server software comes from Homebrew, under each project's own licence. Nothing is sent anywhere: MacServ has no account and no cloud service.

## Add an app

Apps that run in containers are described by short YAML profiles. Anyone can write one and share it in the [apps repository](https://github.com/MacOServe/macserv-apps): see its [format](https://github.com/MacOServe/macserv-apps/blob/main/FORMAT.md) and [how to contribute](https://github.com/MacOServe/macserv-apps/blob/main/CONTRIBUTING.md).
