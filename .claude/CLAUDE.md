# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Backend
```bash
cd backend
npm start          # Runs node server.js on port 5000
```

### Frontend
```bash
cd frontend
yarn start         # Start dev server on port 3000 with --openssl-legacy-provider flag
yarn build         # Production build with --openssl-legacy-provider flag
yarn test          # Run tests
```

## Architecture

### Backend (Express + MongoDB + Socket.io)
- **server.js**: Main entry point, Express server with Socket.io for real-time messaging
- **API Routes**: `/api/user`, `/api/chat`, `/api/message`
- **Database**: MongoDB via Mongoose (connection in config/db.js)
- **Authentication**: JWT tokens (config/generateToken.js) with bcrypt password hashing
- **Real-time**: Socket.io handles user connections, chat rooms, typing indicators, and message delivery

### Frontend (React + Chakra UI)
- **Routing**: React Router v5 with two main pages - Homepage (auth) and Chatpage
- **State Management**: Context API via ChatProvider.js manages user, selectedChat, chats, and notifications
- **UI Framework**: Chakra UI v1 for components
- **WebSocket**: socket.io-client connects to backend for real-time features
- **Authentication**: User info stored in localStorage, protected routes check context

### Key Integration Points
- Frontend connects to backend on port 5000 (requires proxy configuration)
- Socket.io CORS configured for http://localhost:3000
- JWT tokens required for authenticated API endpoints
- Real-time events: setup, join chat, typing, stop typing, new message

## Environment Configuration

Backend requires `.env`:
```
PORT=5000
MONGO_URI=<mongodb_connection_string>
JWT_SECRET=<secret_key>
NODE_ENV=production|development
```