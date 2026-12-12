<div align="center">

# Rolleys — Unofficial WhatsApp Web Client (Android & Desktop)

**A high-performance, Rust-powered WhatsApp Web client with advanced privacy controls, native hooks, and a zero-runtime declarative JSON plugin engine.**

[![Latest Release](https://img.shields.io/github/v/release/Towartz/Rolleys-release-build?style=for-the-badge&color=25D366)](https://github.com/Towartz/Rolleys-release-build/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Towartz/Rolleys-release-build/total?style=for-the-badge&color=blue)](https://github.com/Towartz/Rolleys-release-build/releases)
[![Plugins Market](https://img.shields.io/badge/Plugin%20Market-Rolleys__Plugin-orange?style=for-the-badge)](https://github.com/Towartz/Rolleys_Plugin)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Desktop-lightgrey?style=for-the-badge)](#downloads--installation)

[Download Latest Release](https://github.com/Towartz/Rolleys-release-build/releases/latest) • [Core Features](#core-features) • [Plugin Architecture](#declarative-json-plugin-system) • [Plugin API Docs](https://github.com/Towartz/Rolleys_Plugin/blob/main/PLUGIN_API.md) • [Installation](#downloads--installation)

</div>

---

## Overview

**Rolleys** brings full WhatsApp Web protocol capabilities to **Android** and **Desktop** on top of a native **Rust + UniFFI** core. Built for power users, bot creators, and privacy-conscious users, Rolleys lets you customize message behavior, automate conversations, connect live AI streams and databases, and build interactive button/carousel flows using simple **single-file JSON plugins**—with no Node.js, JavaScript runtime, or external server required.

> **Note:** This repository hosts official compiled distribution builds (`APK` & Desktop binaries) for Rolleys. For community plugins and full developer documentation, visit [Towartz/Rolleys_Plugin](https://github.com/Towartz/Rolleys_Plugin).

---

## Screenshots

<!-- Upload screenshots to an /assets folder in your repo and update these image links -->
| Desktop Interface | Android Interface | Plugin Editor & Console |
| :---: | :---: | :---: |
| ![Desktop Screenshot](https://via.placeholder.com/300x200?text=Desktop+UI) | ![Android Screenshot](https://via.placeholder.com/150x200?text=Android+UI) | ![Plugin Editor](https://via.placeholder.com/250x200?text=JSON+Plugin+Engine) |

---

## Core Features

### Privacy & Stealth Controls
* **Ghost Mode & One-Tick Mode:** Read messages and stay connected without sending read receipts, typing indicators, or online presence—or keep senders on a single tick while messages still arrive locally.
* **View-Once & Anti-Delete Protection:** Save view-once media (`saveViewOnce` / Auto-RVO) and preserve message edit histories and revoked/deleted messages locally.
* **Granular Device Targeting:** Route outbound messages to `all`, `primary` phone only, or `linked` devices only on a per-chat or global basis.
* **Custom Chat Themes & Spoofing:** Apply solid, stock, or custom encrypted wallpapers (`CHAT_THEME_SETTING`), override displayed media durations, or customize message ID styles (`android`, `ios`, `web`, `desktop`).

### Native Protocol Power (370+ Exposed Methods)
* **Full WhatsApp Surface:** Complete programmatic access to 1:1 chats, **Groups**, **Communities**, **WhatsApp Channels (Newsletters)**, **Status Stories** (including audio/link statuses and mentions), **Business Catalogs/Orders**, **Polls**, and **Calls**.
* **Rich & Interactive Message Builders:** Construct native flow interactive buttons (`quick_reply`, `cta_url`, `cta_call`, `cta_copy`, `single_select` lists, `flow` / Galaxy messages), swipeable **Carousels**, **AI Glowing Progress** messages, **Rich Responses** (tables, code blocks, reels, embedded HTML screens), and custom link previews (`openGraph` / `externalAdReply`).

---

## Declarative JSON Plugin System

Unlike traditional WhatsApp bots that require hosting a Node.js server or running untrusted `eval` scripts, **every Rolleys plugin is a single sandboxed JSON file** executed natively by the Rust engine.

### How Plugin Design Works
1. **Three-Stage Message Lifecycle:**
   * **Incoming (`rules.autoResponder` / `rules.onIncoming`):** Trigger on commands, regex, media types, reactions, quoted messages, **button/list/Flow taps (`buttonId`, `buttonName`)**, or **multi-step flow states (`step`, `nextStep`, `clearStep`)**.
   * **Pre-Send (`rules.onBeforeSend`):** Intercept, rewrite, template, attach fake quotes/previews/buttons, mention everyone (`mentionAll`), or cancel outgoing messages before transmission.
   * **Post-Send (`rules.onAfterSend`):** Run follow-up actions (logging, auto-reactions, database sync) immediately after delivery.
2. **Built-in Local SQLite & Cloud Databases:**
   * **Zero-Setup Local SQLite:** Omit connection URLs to automatically get a private per-plugin SQLite database with `autoCreate` tables, rich `where` operators (`gte`, `ilike`, `in`, etc.), atomic `increment` counters, and transactional SQL batches.
   * **Cloud Database Profiles:** Connect directly over HTTPS to **Supabase**, **Turso (libSQL)**, **Neon**, **Cloudflare D1**, **Firebase RTDB / Firestore**, **Upstash Redis**, or custom REST/SQL gateways with a unified response shape (`{db.rows}`, `{db.first}`, `{db.count}`).
3. **Live AI Streaming & HTTP / `curl` Actions:**
   * Paste raw `curl` commands directly into JSON (parsed safely without a shell) or use `httpStream` (SSE / NDJSON) to send a message and **edit it live token-by-token** as AI responses generate.
4. **Control Flow, RPG State & Sandboxed Storage:**
   * Branch with `when`, iterate with `each`, roll dice/loot tables (`{roll:2d6+3}`, `{pick:a|b|c}`), manage persistent KV memory (`remember`/`recall`), or read/write files inside a sandboxed 64 MiB per-plugin storage directory.
5. **Security by Design:**
   * **Encrypted Secrets Vault:** Declare `"secrets": ["API_KEY"]` in JSON and store actual keys in **Plugin Settings → Secrets**. Secrets expand only inside authorized HTTP/DB requests and are automatically redacted (`•••`) in logs and chat replies.
   * **Host Policy & Rate Caps:** Enforce domain allowlists/blocklists, private-IP blocking, per-rule cooldowns, and action rate limits.

### Quick Example: Multi-Step Interactive Button Plugin

Save this in **Plugins → New**, enable it, and test `.menu` directly inside **Note to Self**:

```json
{
  "id": "quick_start_menu",
  "name": "Quick Start Bot",
  "version": "1.0.0",
  "author": "You",
  "enabled": false,
  "rules": {
    "autoResponder": {
      "commands": {
        ".ping": "Pong, {sender}! Time is {time}.",
        ".menu": {
          "reply": "Hi {sender}, pick an action:",
          "nextStep": "main_menu",
          "buttons": [
            { "type": "quick_reply", "id": "btn_info", "text": "About Rolleys" },
            { "type": "url", "text": "Plugin Market", "url": "[https://github.com/Towartz/Rolleys_Plugin](https://github.com/Towartz/Rolleys_Plugin)" }
          ]
        },
        "btn_info": {
          "reply": "Running natively on Rolleys Rust + JSON Engine!",
          "clearStep": true
        }
      }
    }
  }
}
