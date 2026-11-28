Yara Date — Temporary Peer-to-Peer Multiplayer

This build adds a temporary peer-to-peer room system. It does NOT use Supabase, Firebase, or a persistent database.

How to play together:
1. Deploy the contents of this folder to your Vercel project (keep index.html and date-cover.webp together).
2. Both players open the same Vercel URL in a modern browser.
3. Player one enters a name and presses “إنشاء غرفة” with the correct character role.
4. Share the 6-character room code shown on screen with player two.
5. Player two enters their name and the code, then presses “دخول بالكود”.
6. Once connected, both players appear in the same date session. Keep both pages open.

Networking:
- PeerJS uses its public signaling broker only to establish the connection.
- Gameplay data, chat, orders, gestures, hand-holding state and voice signaling are sent over a direct WebRTC peer connection.
- No persistent room records or player accounts are stored by this game.
- Both players need an internet connection. Some restrictive networks may block peer-to-peer WebRTC; if so, try another network/browser.
- Voice chat requires microphone permission and HTTPS (Vercel provides HTTPS).

Included game features:
- Waiter service, menu and food delivery.
- Character reactions, chat, gestures, slow dance and table hand-holding.
- Performance presets, cinematic camera, screenshots, night/sunset, rain and shooting stars.
- Temporary shared room and peer-to-peer synchronization.

Controls:
- ✨ opens enhancements.
- 🌧️ toggles rain; 🌙 changes ambience.
- ⚙️ cycles performance presets; 📸 saves a screenshot.
- 💃 starts a slow dance; 🤝 toggles hand-holding.
- 🚶 enables WASD roaming; 🌠 triggers a shooting star.
- 🎙️ enables voice chat after microphone permission.
