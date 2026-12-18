# Daily Lens

A tiny daily diary based on Dan Koe's *"How to launch into a completely new life"* protocol.
You write only three things a day:

1. **Quests:** 2–3 actions the person you're becoming would simply do.
2. **Question:** one "interrupt autopilot" question that changes each day (280 characters max).
3. **Direction:** did today move you toward *the life you want* or *the life you hate*?

You set up **the game** once and revise it when it changes: anti-vision, vision,
1-year mission, 1-month boss fight, and rules. Your vision and anti-vision stay at the
top of the page as a daily reminder.

Only today is editable. Past days are read-only.

## Install

Open the hosted page, then:

- **iPhone / iPad (Safari):** Share → *Add to Home Screen*
- **Android (Chrome):** menu → *Install app*
- **Desktop (Chrome / Edge):** the install icon in the address bar

It works offline after the first visit.

## Your data

Everything is stored on your device in the browser's local storage. Nothing is sent anywhere.
Use **Export** to save a backup file and **Import** to restore it or move to another device.
Clearing your browser's site data deletes your entries, so export now and then.

## Run locally

It's plain HTML with no build step:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

Opening `index.html` directly also works, but install and offline mode need http(s).
