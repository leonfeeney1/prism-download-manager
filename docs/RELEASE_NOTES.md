# Prism 1.7.1 — Windows startup fix.

## What's new in 1.7.1

* **Fixed: Prism would not open on some Windows PCs.** 1.7.0 needed the Microsoft C++
  runtime (msvcp140.dll) because of the new RAR extraction code, and fresh Windows
  installs do not have it. The Windows build now carries the runtime inside the app,
  so it opens everywhere with nothing extra to install. If 1.7.0 will not open for you,
  install this version over it.

# Prism 1.7.0 — Fork release: synced with upstream 1.4.1.

A fast, open-source download manager for Windows, Linux and macOS, with browser integration
and video downloads.

## What's new in 1.7.0

This release merges everything upstream shipped from 1.2.5 to 1.4.1 into the fork, on top of
all the fork features (multi-source downloads, LAN share, phone remote, dead-link checker,
headless-browser downloads, Ask Prism, network bonding).

* **Prism Send (beta).** Send files, folders and text to phones and computers on the same
  Wi-Fi, straight from your downloads. Compatible with LocalSend, so it works with the
  LocalSend apps too.
* **Archives unpack themselves.** ZIP, 7z, RAR and tar files can be extracted when they
  finish, with your saved passwords, and opened when done if you ask.
* **MCP & CLI control.** AI agents (Claude, Cursor, VS Code and other MCP apps) and scripts
  can drive Prism: add downloads, follow them, pause, resume, set speed limits and read
  statistics. Off until you turn it on in Settings.
* **Download statistics.** See what you downloaded, from where, and how fast — with sites
  you list left out.
* **Faster from slow-starting servers.** Downloads from Real-Debrid and similar hosts speed
  up as they go instead of staying slow.
* **Open files when they finish**, a setup guide in Settings, lightweight mode for older
  PCs, custom sounds, announcements you can turn off, and eight new languages (Bengali,
  Greek, Persian, Armenian, Japanese, Portuguese, Russian, Vietnamese).
* **Security and reliability fixes** from upstream, including safer archive extraction and
  torrent file handling, plus macOS and Linux fixes.

Hugging Face model downloads stay removed in this fork, as before.
