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

**This is a beta, and it isn't notarised by Apple yet.** The first time you open it, macOS says it can't check MacServ: click **Done**, then open **System Settings › Privacy & Security**, scroll down to the message about MacServ and click **Open Anyway**. You only need to do this once.

</section>

<img class="shot" src="{{ '/assets/screenshots/overview.png' | relative_url }}" alt="MacServ's Overview: services, alerts and this Mac at a glance">

## What it does

- **Websites:** Apache with virtual hosts, aliases, redirects, password-protected folders, WebDAV and caching. Each website's PHP can run as its own account.
- **HTTPS:** self-signed certificates, certificate requests, or Let's Encrypt with automatic renewal.
- **PHP:** several versions side by side, a version for each website, and its settings and extensions.
- **Databases:** MariaDB and PostgreSQL, with users, nightly backups and a database for each site, plus Valkey for apps' caches and queues.
- **Apps:** install WordPress, MediaWiki, Nextcloud, Vaultwarden, Immich, Paperless-ngx, Docmost, Forgejo, Jellyfin and more, each with its own website. More come from [community app profiles](https://github.com/MacOServe/macserv-apps), or import a `docker-compose.yml`.
- **Sign-in:** one login, with an optional one-time code or passkey, in front of your apps.
- **Containers:** Linux containers with Apple's own container tool, behind websites on this Mac.
- **File sharing:** SMB shares and Time Machine destinations with macOS's own server, and sharing-only accounts and groups.
- **This Mac:** backups on a schedule, scheduled tasks, power and sleep, built-in services, and system information.
- **Monitoring:** live status, graphs and alerts, and safe updates with rollback.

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
