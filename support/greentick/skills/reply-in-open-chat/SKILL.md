---
name: reply-in-open-chat
description: "Reply with text or media in an open WhatsApp chat. Use when the user wants to answer a customer who messaged recently."
version: 1.0.0
author: GreenTick
license: MIT
platforms: [linux, macos, windows]
tags: [WhatsApp, GreenTick, Live Chat]
related_skills: [choose-account]
---

Resolve the account with the greentick:choose-account skill first.

1. Call `list_conversations` and read `sessionExpiresAt`. Text and media need an open 24-hour window.
2. If the window is closed, say so and offer an approved template instead. Do not call `send_message` for text.
3. Send only after the user asks. Call `send_message` with `to` set to that chat's `contactWaId` digits, or `send_conversation_media` for a file they already have. Do not pass the customer's number as `phoneNumberRef` or `phoneNumberId`. Omit those when the account has one line.
4. Do not describe a failed send as delivered.
