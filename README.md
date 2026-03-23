# Lumi Server

Backend server for Lumi Chat application.

## Features
- JWT Authentication
- Real-time messaging with Socket.IO
- Group chat support
- Voice/Video call signaling (WebRTC)
- File upload support
- SQLite database with Bun

## Running

```bash
bun install
bun run index.ts
```

Server runs on port 3030 by default.

## Environment Variables

- `JWT_SECRET` - Secret key for JWT tokens (optional, has default)
- `PORT` - Server port (default: 3030)
