# Live Now – Mobile Live Streaming Architecture

This repository documents how Live Now approaches mobile-first live streaming
for sports and mobile games.

The focus is on system design, feature separation, and streaming workflows,
rather than source code, SDKs, or implementation details.

---

## What is Live Now?

Live Now is a mobile live streaming application designed for creators who stream
directly from their phones.

Instead of relying on desktop-based broadcasting tools, Live Now provides
mobile-first production features that are suitable for both sports and
mobile game streaming.

The system is built to support real-time interaction, overlays, and low-latency
streaming on mobile networks.

---

## Core Use Cases

Live Now is designed around two primary and clearly separated use cases.

---

## Use Case 1: Sports Live Streaming

Live Now supports sports live streaming with features commonly found in
professional sports broadcasts.

Key characteristics:

- Live sports streaming from mobile devices
- Instant replay for sports events
- Scoreboard and match overlays
- Real-time interaction with viewers
- Mobile-first production without desktop setups

Instant replay is designed specifically for sports scenarios such as football
and other competitive events. It is not intended for mobile game streaming.

---

## Use Case 2: Mobile Game Streaming

Live Now also supports mobile game streaming, optimized for modern short-form
video platforms.

Key characteristics:

- Vertical layouts for TikTok, YouTube Shorts, and Instagram Reels
- Custom screen capture sizes for different aspect ratios
- Facecam support while streaming games
- Floating chat overlays for real-time audience interaction
- Privacy protection when entering passwords or personal information

This use case focuses on creators who stream mobile games directly from their
phones while interacting with viewers.

---

## Key Features Explained

### Instant Replay (Sports Only)

Live Now supports instant replay specifically for sports live streaming.
This allows key moments such as goals or fouls to be replayed during a live match,
similar to professional sports broadcasts.

Instant replay is not used for mobile game streaming.

---

### Vertical Streaming Support

The system supports vertical layouts and custom capture sizes, making it suitable
for streaming mobile games to short-form platforms such as TikTok, YouTube Shorts,
and Instagram Reels.

This allows creators to produce content that fits native platform formats.

---

### Facecam and Floating Chat

Live Now integrates facecam and floating chat overlays, allowing creators to
stream games while showing their reactions and reading live chat at the same time.

This interaction model is designed for mobile-first creators.

---

### Privacy Protection

The app provides protection mechanisms to prevent sensitive information, such as
passwords or personal data, from being exposed during live streams.

This is especially important when streaming directly from a personal mobile device.

---

## Conceptual Streaming Flow

At a high level, Live Now follows this conceptual flow:

1. Capture video and audio directly on the mobile device
2. Apply real-time overlays such as scoreboards, facecam, or UI layers
3. Encode and stream using mobile-optimized pipelines
4. Distribute the live stream to supported platforms
5. Handle interactive features such as chat and replay in real time

The system is designed to minimize latency while remaining stable on mobile
networks.

---

## Why Mobile-First Matters

Traditional live streaming tools are often designed for desktop environments and
require complex setups.

Live Now is built specifically for mobile creators, which enables:

- Faster setup and onboarding
- Fewer hardware dependencies
- Better support for vertical video
- More natural interaction during live streams
- Reliable streaming on mobile networks

This approach is particularly important for sports and mobile game creators who
stream directly from their phones.

---

## Related Links

- Live Now homepage: https://livenow.one/

- Mobile sports streaming with instant replay and scoreboards:  
  updating...

- Streaming mobile games to TikTok, Shorts, and Reels with facecam:  
  updating...

---

## Disclaimer

This repository is intended for documentation and technical explanation purposes
only. It does not contain proprietary source code or internal implementation
details.
