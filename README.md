📐 Architecture

### 1. Client (React)

    1. Capture microphone audio via getUserMedia.

    2. Create RTCPeerConnection with STUN config.

    3. Send SDP offer/answer + ICE candidates via signalling server.

    4. Play remote audio stream.

### 2. Server (Express)

    1. WebSocket endpoints for signalling (offer, answer, ICE).

    2. Store user/session info in NeonDB.

    3. Relay signalling messages between peers.

    4. (Future: integrate TURN relay if needed).

### 3. Database (NeonDB)

    1. Tables: users, sessions, calls.

    2. Store metadata (user IDs, active sessions, call logs).

    3. Keep signalling ephemeral in memory, persist only essentials.
