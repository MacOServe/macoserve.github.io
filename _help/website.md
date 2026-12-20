---
layout: help
permalink: /help/website/
title: "Host a website"
symbol: globe
order: 2
image: web.png
---

Web serves websites from folders on this Mac.

1. Open **Web** and click **Install**, then **Start**.
1. Put your site's files (starting with **index.html**) in the web folder shown in **Settings › Sites › Default**, or choose another folder there.
1. To host more sites, click **+** in **Settings › Sites** and give each one its own domain name and folder.
1. Click **Save**. Open the site with **Open in Browser** on Web's Overview.

## Tips

- Other computers reach the site at this Mac's address (shown at the top of Overview).
- To test a domain name before it's on the internet, add it to /etc/hosts on the computer you're testing from.
- Right-click a website in **Settings › Sites** and choose **Back Up Folder…** to save a zip of its web folder.
- In a website's **Options**, **CORS** lets pages on other addresses read it (for APIs), and **Browser caching** can switch caching off while you work on a site.
- A website that serves **An app (proxy)** has a **Framework** menu that fills in the usual port for Vite, Rails, Django, Flask and others.
- A website set to **This Mac only** (address 127.0.0.1) also answers on the IPv6 address ::1, so names ending in .localhost work in the browser.
