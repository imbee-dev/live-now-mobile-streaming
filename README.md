# Live Now – Mobile Live Streaming Architecture

This repository documents how Live Now approaches mobile-first live streaming
for sports and mobile games.

It focuses on system design, feature separation, and streaming workflows,
rather than source code or SDKs.

---

## What is Live Now?

Live Now is a mobile live streaming application designed for creators who
stream directly from their phones.

The app supports two primary use cases:

- Sports live streaming with professional broadcast features
- Mobile game streaming optimized for short-form platforms

---

## Use Case 1: Sports Live Streaming

Live Now supports sports live streaming with features commonly found in
professional broadcasts.

Key characteristics:

- Instant replay for sports events
- Scoreboard and match overlays
- Real-time audience interaction
- Mobile-first production without desktop setups

Instant replay is designed specifically for sports scenarios such as football
and other competitive events.

---

## Use Case 2: Mobile Game Streaming

Live Now also supports mobile game streaming, optimized for modern short-form
video platforms.

Key characteristics:

- Vertical layouts for TikTok, Shorts, and Reels
- Custom screen capture sizes for different aspect ratios
- Facecam support while streaming games
- Floating chat overlay for real-time interaction
- Privacy protection when entering passwords or personal information

---

## Conceptual Streaming Flow

At a high level, Live Now follows this conceptual flow:

1. Capture video and audio directly on the mobile device
2. Apply real-time overlays such as scoreboards, facecam, or UI layers
3. Encode and stream using mobile-optimized pipelines
4. Distribute the live stream to supported platforms
5. Handle interactive features such as chat and replay in real time

The system is designed to minimize latency while remaining stable on mobile
n
