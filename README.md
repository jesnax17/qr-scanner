# qr-scanner

## Problem Statement
Malicious QR codes and shortened links are increasingly being used in phishing and malware campaigns to steal credentials or compromise user devices. Users often scan these codes blindly without any context on where the destination URL will lead them.
---
## Google AI Usage
### Tools / Models Used
- Google Gemini API (Mocked local simulation mapped to `aiService`)

### How Google AI Was Used
The app integrates intelligent scanning by passing the extracted raw URL from the QR scanner into a dynamic threat analysis engine. The engine acts as an AI evaluator capable of recognizing deep URL patterns, sketchy top-level domains (`.xyz`, `.tk`), or implicit phishing indicators. The AI logic was orchestrated systematically via the Google Antigravity framework environment guidelines.
---
## Proof of Google AI Usage
Attach screenshots in a `/proof` folder to prove your usage of intelligent logic constraints.

![AI Proof](./proof/screenshot1.png)

---
## Screenshots 
Add project screenshots to the `./assets` directory showing the camera view and the red/orange/green warning screens:

![Scanner](#)(https://drive.google.com/file/d/1uepZ6-LxXPIcCCij25NZWxxjT2DJKqSS/view?usp=drive_link)  
![Alert Modal](#)(https://drive.google.com/file/d/1uICpXreWYY-OpB0ovps16r9gQXEbEO5f/view?usp=drive_link)

---
## Demo Video
[Watch Demo](#)(https://drive.google.com/file/d/1DJ4jezLJ1yuAlRNCoXL9SHwN21T-XDPc/view?usp=drive_link)

---

## Installation Steps
Our frontend application uses Vite and NPM.

```bash
# Clone the repository
git clone https://github.com/gtech-mulearn/build-with-ai # (or your fork)

# Go to project folder
cd LOLO

# Install dependencies
npm install

# Run the project
npm run dev
```
