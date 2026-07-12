# Pulse — Anxiety First-Aid Tool

Pulse is a calming, client-side web application designed to serve as a "digital first-aid kit" for your nervous system. It helps users manage anxiety, stress, or panic attacks through guided breathing, generative audio, and psychological grounding techniques.

Built entirely in a single HTML file using vanilla JavaScript, CSS, and [Tone.js](https://tonejs.github.io/), Pulse requires no backend, build tools, or data storage. It is designed to be ephemeral, private, and immediately accessible.

## Features

### 1. Guided Breathing Orb
A large, smoothly animating circular orb guides your breathing. By synchronizing your breath with the expanding (inhale) and contracting (exhale) orb, you can physically slow down your heart rate and signal your nervous system to relax.

**Available Patterns:**
- **Box Breathing (4-4-4-4):** Inhale for 4s, hold for 4s, exhale for 4s, hold for 4s. Excellent for maintaining focus and calming the mind under pressure.
- **4-7-8 Relaxing Breath:** Inhale for 4s, hold for 7s, exhale for 8s. A widely used technique for deep relaxation and preparing for sleep.
- **Coherent Breathing (5.5-5.5):** Inhale for 5.5s, exhale for 5.5s. Helps balance the autonomic nervous system.

### 2. Generative Ambient Audio
Using Tone.js, the app generates a soft, evolving audio pad that swells in volume and brightness as you inhale, and fades as you exhale. This dynamic audio loop feels alive and breathes with you, helping to block out distracting background noise without requiring you to look at the screen.

### 3. 🚨 Panic Mode & 5-4-3-2-1 Grounding
For moments of acute overwhelm or panic, the Panic Mode button provides immediate intervention:
- Instantly switches to the deeply relaxing 4-7-8 breathing pattern.
- Dims the UI to reduce visual stimulation.
- Opens an interactive **5-4-3-2-1 Grounding Guide**. This well-known psychological technique interrupts racing thoughts by forcing your brain to focus on your physical environment (5 things you can see, 4 you can touch, etc.).

### 4. ❤️ Pulse Reader (Camera Heart Rate Estimation)
The app includes an experimental remote photoplethysmography (rPPG) feature. By placing your fingertip over your device's rear camera (and flashlight), the app analyzes the micro-fluctuations in the red color channel of the video feed as blood pumps through your skin. 

This allows you to view an estimated Beats Per Minute (BPM) on screen, providing visual reassurance as your heart rate settles during the breathing exercises. *(Note: Camera access must be granted, and processing happens entirely on your device).*

## Tech Stack & Constraints

- **Single-File Architecture:** Everything (HTML structure, CSS styling, and JavaScript logic) is contained within `index.html`.
- **Vanilla Web Technologies:** No frameworks (React, Vue, etc.) are used, ensuring extremely fast load times.
- **Audio Synthesis:** [Tone.js](https://tonejs.github.io/) is loaded via CDN to generate the ambient drone procedurally in the browser.
- **Privacy First:** No data is stored or sent to any server. The heart rate estimation processes video frames locally and discards them immediately.

## How to Run

Because this is a vanilla HTML file, you can simply open it in any modern web browser.

1. Clone or download this repository.
2. Double-click `index.html` to open it in your default browser.
3. *Note: Modern browsers require a user interaction (like clicking a button) before they allow audio playback. Click the "Start" button to initialize the Tone.js audio context.*

## Disclaimer

**Pulse is a relaxation tool, not a medical device.** It is not intended to diagnose, treat, cure, or prevent any disease, and it is not a substitute for professional medical or mental health care. The heart rate estimation is an experimental feature and should not be relied upon for medical telemetry.
