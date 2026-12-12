# JARVIS Mobile Prototype

This is a mobile-first web prototype designed to be tested from a phone.

## What works in this prototype
- JARVIS-themed mobile interface
- Tap-to-speak voice input where the browser supports Web Speech Recognition
- Basic voice commands for YouTube, YouTube Music, Spotify, Facebook and Maps
- Music search handoff to YouTube Music or Spotify web destinations
- Call and SMS composer handoff to the phone's supported handler
- TTS greeting using a low-pitch/slow-rate voice preference (actual voice depends on device/browser)

## What is NOT implemented yet
- No AI model/API is connected. Unknown commands are identified as requiring the AI Brain.
- No always-on wake word; microphone listening works only after user taps the microphone and while the page is active.
- No universal control of every installed app. Each app requires supported links, intents, APIs, or OS integration.
- No direct Wi-Fi/Bluetooth toggling or flashlight control from the browser.
- No silent SMS sending or automatic calls.
- No universal playback control across every music service. Real integrations require each provider's supported APIs, permissions, and sometimes developer approval.

## Run / install
This folder needs to be hosted over HTTPS for PWA installation and microphone access.
A practical phone-only path is to upload these files to a Git repository using the GitHub mobile website/app, then enable GitHub Pages. Open the published HTTPS URL in Chrome (Android) or Safari (iPhone) and use the browser's Add to Home Screen / Install option where available.

## Next native development step
- Android: build a Kotlin integration layer for app discovery, approved intents, audio/media sessions, and permitted system settings shortcuts.
- iOS: build Swift App Intents / Shortcuts integrations and provider-specific media actions within Apple's allowed APIs.
- Add an AI backend with explicit tool/function calling and user confirmation for sensitive actions.
- Add a permission/privacy screen, audit log, and secure settings.
