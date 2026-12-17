 Wireline

**Direct device-to-device file and text sharing straight in the browser.**

🔗 Live Demo:** [https://baaz4381.github.io/wireline/](https://baaz4381.github.io/wireline/)

Wireline opens a direct, encrypted peer-to-peer connection between two browsers using WebRTC. There are no accounts, no cloud uploads, and no artificial file-size caps—files and real-time text travel straight from one screen to another.

Key Features
- **Peer-to-Peer Encrypted Transfers:** Uses WebRTC to establish a direct encrypted channel between browsers so files are never stored on a server.
- **Instant QR & ID Pairing:** Connect two devices in seconds by scanning a QR code or pasting a peer ID.
- **Live Text Sharing:** Syncs text as you type across devices without emailing or messaging yourself.
- **No Artificial Size Limits:** Transfers are bound only by browser memory and network speed rather than server upload tiers.
- **Zero Setup & Zero History:** Runs as a lightweight single-page web app; closing the tab ends the session with nothing left behind.

 How to Use
1. Open [Wireline](https://baaz4381.github.io/wireline/) on both devices.
2. Scan the generated QR code or copy-paste the Peer ID from one device into the other.
3. Drag and drop any file or type into the text share box to send immediately.

## Running Locally
Because Wireline is built with standard web technologies, you can run it anywhere:
```bash
git clone https://github.com
cd wireline
# Open index.html directly in your browser or serve with any static server
```

## Roadmap
- Chunked streaming & transfer resume for interrupted connections
- Multi-file batch transfers and folder zipping
- Automated end-to-end WebRTC connection tests

## License
This project is licensed under the MIT License.
