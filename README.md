# 💬 Talkative - Real-Time Chat Application

<div align="center">

  ![MERN Stack](https://img.shields.io/badge/MERN-Stack-green)
  ![Socket.io](https://img.shields.io/badge/Socket.io-Realtime-blue)
  ![License](https://img.shields.io/badge/License-ISC-yellow)
  ![Node Version](https://img.shields.io/badge/Node-14.20.1-brightgreen)

  A modern, feature-rich real-time chat application built with the MERN stack and Socket.io

  [Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Tech Stack](#-tech-stack) • [API Docs](#-api-documentation)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Demo](#-demo)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [Running the Application](#-running-the-application)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Socket Events](#-socket-events)
- [Database Schema](#-database-schema)
- [Authentication Flow](#-authentication-flow)
- [Deployment](#-deployment)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)
- [Acknowledgments](#-acknowledgments)

## 🌟 Overview

Talkative is a full-stack real-time chat application that enables users to communicate through instant messaging. Built with modern web technologies, it offers a seamless chatting experience with features like group chats, real-time notifications, typing indicators, and more. The application uses JWT authentication for security and Socket.io for real-time bidirectional communication.

### Key Highlights:
- 🔐 Secure authentication with JWT tokens
- 💬 Real-time messaging with Socket.io
- 👥 One-on-one and group chat support
- 🔔 Real-time notifications
- 📱 Fully responsive design
- 🎨 Modern UI with Chakra UI
- ⚡ Fast and scalable architecture

## ✨ Features

### Core Features
- **User Authentication**
  - Secure signup with encrypted passwords
  - Login with email and password
  - JWT token-based authentication
  - Protected routes and API endpoints

- **Chat Functionality**
  - One-on-one private messaging
  - Group chat creation and management
  - Real-time message delivery
  - Message history persistence
  - Search users to start new conversations

- **Group Chat Management**
  - Create new group chats
  - Add/remove group members
  - Rename group chats
  - Admin privileges for group creators

- **Real-Time Features**
  - Instant message delivery
  - Typing indicators
  - Online/offline status (planned)
  - Real-time notifications for new messages
  - Message read receipts (planned)

### UI/UX Features
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern Interface** - Clean and intuitive UI built with Chakra UI
- **Theme Support** - Light theme with potential for dark mode
- **Loading States** - Skeleton screens and loading animations
- **Toast Notifications** - User feedback for actions
- **Modal Dialogs** - For user profiles, group creation, etc.

## 🎥 Demo

### Screenshots

<details>
<summary>Click to view screenshots</summary>

#### Login Page
![Login Page](https://via.placeholder.com/800x450?text=Login+Page)

#### Signup Page
![Signup Page](https://via.placeholder.com/800x450?text=Signup+Page)

#### Chat Dashboard
![Chat Dashboard](https://via.placeholder.com/800x450?text=Chat+Dashboard)

#### Group Chat
![Group Chat](https://via.placeholder.com/800x450?text=Group+Chat)

#### User Profile
![User Profile](https://via.placeholder.com/800x450?text=User+Profile)

</details>

### Live Demo
🔗 [Live Demo Link](#) (Add your deployed application link here)

### Video Walkthrough
📹 [Video Tutorial](#) (Add your video tutorial link here)

## 🛠 Tech Stack

### Frontend
| Technology | Purpose | Version |
|------------|---------|---------|
| React.js | UI Framework | 17.0.2 |
| Chakra UI | Component Library | 1.6.2 |
| Socket.io-client | WebSocket Client | 4.1.2 |
| React Router | Navigation | 5.2.0 |
| Axios | HTTP Client | 0.21.1 |
| Context API | State Management | Built-in |
| React Lottie | Animations | 1.2.3 |

### Backend
| Technology | Purpose | Version |
|------------|---------|---------|
| Node.js | Runtime Environment | 14.20.1 |
| Express.js | Web Framework | 4.17.1 |
| MongoDB | Database | 5.x |
| Mongoose | ODM | 5.12.9 |
| Socket.io | WebSocket Server | 4.1.2 |
| JWT | Authentication | 8.5.1 |
| Bcrypt.js | Password Hashing | 2.4.3 |
| Dotenv | Environment Variables | 9.0.2 |

### Development Tools
- Nodemon - Auto-restart server on changes
- CORS - Cross-origin resource sharing
- Colors - Console output styling
- Express Async Handler - Async error handling

## 📦 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14.20.1 or higher) - [Download](https://nodejs.org/)
- **MongoDB** - [Download](https://www.mongodb.com/try/download/community) or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- **Git** - [Download](https://git-scm.com/)
- **npm** or **yarn** package manager

### System Requirements
- **OS**: Windows 10/11, macOS 10.15+, or Linux
- **RAM**: Minimum 4GB (8GB recommended)
- **Storage**: At least 500MB free space

## 🚀 Installation

### 1. Clone the Repository

```bash
# Clone the repository
git clone https://github.com/yourusername/talkative-chat-app.git

# Navigate to the project directory
cd talkative-chat-app
```

### 2. Install Backend Dependencies

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Or using yarn
yarn install
```

### 3. Install Frontend Dependencies

```bash
# Navigate to frontend directory
cd ../frontend

# Install dependencies
npm install

# Or using yarn
yarn install
```

### 4. Setup MongoDB

#### Option 1: Local MongoDB
1. Install MongoDB Community Server
2. Start MongoDB service
3. Create a new database named `talkative`

#### Option 2: MongoDB Atlas (Recommended)
1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Create a database user
4. Get your connection string

## 🔐 Environment Variables

### Backend Configuration

Create a `.env` file in the `backend` directory:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/talkative?retryWrites=true&w=majority

# Authentication
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# Optional: Frontend URL (for CORS)
CLIENT_URL=http://localhost:3000
```

#### Environment Variables Explained:
- `PORT`: Server port number (default: 5000)
- `NODE_ENV`: Environment mode (development/production)
- `MONGO_URI`: MongoDB connection string
- `JWT_SECRET`: Secret key for JWT token generation (use a strong, random string)
- `CLIENT_URL`: Frontend URL for CORS configuration

### Frontend Configuration

The frontend uses the following default configuration:
- API URL: `http://localhost:5000`
- Socket URL: `http://localhost:5000`

To change these, create a `.env` file in the `frontend` directory:

```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_SOCKET_URL=http://localhost:5000
```

## 🏃‍♂️ Running the Application

### Development Mode

#### Start Backend Server

```bash
# Navigate to backend
cd backend

# Run with nodemon (auto-restart on changes)
npm run dev

# Or run normally
npm start
```

The backend server will start on `http://localhost:5000`

#### Start Frontend Application

```bash
# Navigate to frontend
cd frontend

# Start React development server
npm start

# Or with yarn
yarn start
```

The frontend will open automatically at `http://localhost:3000`

### Production Mode

#### Backend Production Build

```bash
cd backend
NODE_ENV=production npm start
```

#### Frontend Production Build

```bash
cd frontend

# Create production build
npm run build

# Or with yarn
yarn build
```

The optimized production files will be in `frontend/build/`

## 📁 Project Structure

```
talkative-chat-app/
│
├── 📂 backend/
│   ├── 📂 config/
│   │   ├── db.js                 # MongoDB connection configuration
│   │   └── generateToken.js      # JWT token generation utility
│   │
│   ├── 📂 controllers/
│   │   ├── chatControllers.js    # Chat-related business logic
│   │   ├── messageControllers.js # Message handling logic
│   │   └── userControllers.js    # User authentication & management
│   │
│   ├── 📂 middleware/
│   │   ├── authMiddleware.js     # JWT authentication middleware
│   │   └── errorMiddleware.js    # Error handling middleware
│   │
│   ├── 📂 models/
│   │   ├── chatModel.js          # Chat schema definition
│   │   ├── messageModel.js       # Message schema definition
│   │   └── userModel.js          # User schema definition
│   │
│   ├── 📂 routes/
│   │   ├── chatRoutes.js         # Chat API endpoints
│   │   ├── messageRoutes.js      # Message API endpoints
│   │   └── userRoutes.js         # User API endpoints
│   │
│   ├── server.js                 # Express server & Socket.io setup
│   ├── package.json              # Backend dependencies
│   ├── .env                      # Environment variables (not in repo)
│   └── .env.example              # Environment variables template
│
├── 📂 frontend/
│   ├── 📂 public/
│   │   ├── index.html            # HTML template
│   │   └── favicon.ico           # App icon
│   │
│   ├── 📂 src/
│   │   ├── 📂 components/
│   │   │   ├── 📂 Authentication/
│   │   │   │   ├── Login.js     # Login component
│   │   │   │   └── Signup.js    # Signup component
│   │   │   │
│   │   │   ├── 📂 miscellaneous/
│   │   │   │   ├── GroupChatModal.js       # Group creation modal
│   │   │   │   ├── ProfileModal.js         # User profile modal
│   │   │   │   ├── SideDrawer.js          # Navigation drawer
│   │   │   │   └── UpdateGroupChatModal.js # Group update modal
│   │   │   │
│   │   │   ├── Chatbox.js       # Main chat area component
│   │   │   ├── ChatLoading.js   # Loading skeleton
│   │   │   ├── MyChats.js       # Chat list sidebar
│   │   │   ├── ScrollableChat.js # Message display component
│   │   │   ├── SingleChat.js    # Individual chat component
│   │   │   └── UserAvatar/      # Avatar components
│   │   │
│   │   ├── 📂 Context/
│   │   │   └── ChatProvider.js  # Global state management
│   │   │
│   │   ├── 📂 Pages/
│   │   │   ├── Chatpage.js      # Main chat page
│   │   │   └── Homepage.js      # Landing/auth page
│   │   │
│   │   ├── 📂 config/
│   │   │   └── ChatLogics.js    # Chat utility functions
│   │   │
│   │   ├── App.js               # Root component
│   │   ├── App.css              # Global styles
│   │   └── index.js             # React entry point
│   │
│   ├── package.json              # Frontend dependencies
│   └── README.md                 # Create React App readme
│
├── 📂 .claude/                   # Claude AI configuration
│   └── CLAUDE.md                # Project guide for Claude AI
│
├── .gitignore                    # Git ignore rules
├── README.md                     # Project documentation (this file)
└── LICENSE                       # Project license

```

## 📡 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Authentication Headers
```javascript
{
  "Content-Type": "application/json",
  "Authorization": "Bearer <jwt_token>"
}
```

### User Endpoints

#### 1. Register User
```http
POST /api/user
```
**Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securepassword123",
  "pic": "https://example.com/avatar.jpg" // optional
}
```
**Response:**
```json
{
  "_id": "user_id",
  "name": "John Doe",
  "email": "john@example.com",
  "pic": "avatar_url",
  "token": "jwt_token"
}
```

#### 2. Login User
```http
POST /api/user/login
```
**Body:**
```json
{
  "email": "john@example.com",
  "password": "securepassword123"
}
```

#### 3. Search Users
```http
GET /api/user?search=john
```
**Headers:** Requires authentication

### Chat Endpoints

#### 1. Access/Create One-on-One Chat
```http
POST /api/chat
```
**Body:**
```json
{
  "userId": "other_user_id"
}
```

#### 2. Fetch All Chats
```http
GET /api/chat
```

#### 3. Create Group Chat
```http
POST /api/chat/group
```
**Body:**
```json
{
  "name": "Project Team",
  "users": ["user_id_1", "user_id_2", "user_id_3"]
}
```

#### 4. Rename Group
```http
PUT /api/chat/rename
```
**Body:**
```json
{
  "chatId": "chat_id",
  "chatName": "New Group Name"
}
```

#### 5. Add User to Group
```http
PUT /api/chat/groupadd
```
**Body:**
```json
{
  "chatId": "chat_id",
  "userId": "user_to_add_id"
}
```

#### 6. Remove User from Group
```http
PUT /api/chat/groupremove
```
**Body:**
```json
{
  "chatId": "chat_id",
  "userId": "user_to_remove_id"
}
```

### Message Endpoints

#### 1. Send Message
```http
POST /api/message
```
**Body:**
```json
{
  "content": "Hello, how are you?",
  "chatId": "chat_id"
}
```

#### 2. Get All Messages
```http
GET /api/message/:chatId
```

## 🔌 Socket Events

### Client Events (Emit)

| Event | Description | Data |
|-------|-------------|------|
| `setup` | Initialize socket connection | `userData` object |
| `join chat` | Join a chat room | `chatId` string |
| `new message` | Send a new message | `message` object |
| `typing` | User started typing | `roomId` string |
| `stop typing` | User stopped typing | `roomId` string |

### Server Events (Listen)

| Event | Description | Data |
|-------|-------------|------|
| `connected` | Socket connection established | None |
| `message received` | New message received | `message` object |
| `typing` | Someone is typing | None |
| `stop typing` | Someone stopped typing | None |

### Socket.io Implementation Example

```javascript
// Client-side
import io from 'socket.io-client';

const socket = io('http://localhost:5000');

// Connect and setup
socket.emit('setup', userData);

// Join a chat room
socket.emit('join chat', chatId);

// Send message
socket.emit('new message', messageData);

// Listen for messages
socket.on('message received', (newMessage) => {
  // Handle new message
});
```

## 🗄 Database Schema

### User Schema
```javascript
{
  name: { type: String, required: true },
  email: { type: String, unique: true, required: true },
  password: { type: String, required: true },
  pic: {
    type: String,
    default: "https://icon-library.com/images/anonymous-avatar-icon/anonymous-avatar-icon-25.jpg"
  },
  isAdmin: { type: Boolean, default: false }
}
```

### Chat Schema
```javascript
{
  chatName: { type: String, trim: true },
  isGroupChat: { type: Boolean, default: false },
  users: [{ type: ObjectId, ref: "User" }],
  latestMessage: { type: ObjectId, ref: "Message" },
  groupAdmin: { type: ObjectId, ref: "User" }
}
```

### Message Schema
```javascript
{
  sender: { type: ObjectId, ref: "User" },
  content: { type: String, trim: true },
  chat: { type: ObjectId, ref: "Chat" },
  readBy: [{ type: ObjectId, ref: "User" }]
}
```

## 🔐 Authentication Flow

1. **User Registration**
   - User provides name, email, password
   - Password is hashed using bcrypt
   - User document created in MongoDB
   - JWT token generated and returned

2. **User Login**
   - Email and password validated
   - Password compared with hashed version
   - JWT token generated and returned
   - Token stored in localStorage

3. **Protected Routes**
   - Client sends token in Authorization header
   - Server middleware verifies token
   - User data extracted from token
   - Access granted or denied

4. **Token Expiry**
   - Tokens expire after set duration
   - Client redirected to login on expiry
   - Refresh token mechanism (planned)

## 🚢 Deployment

### Backend Deployment (Heroku)

1. **Prepare for deployment:**
```bash
cd backend
# Ensure package.json has start script
# Add Procfile
echo "web: node server.js" > Procfile
```

2. **Deploy to Heroku:**
```bash
heroku create talkative-backend
heroku config:set NODE_ENV=production
heroku config:set MONGO_URI=your_mongodb_uri
heroku config:set JWT_SECRET=your_jwt_secret
git push heroku main
```

### Frontend Deployment (Netlify/Vercel)

1. **Update API URL:**
```javascript
// In frontend code, update API URL
const API_URL = process.env.REACT_APP_API_URL || 'https://your-backend-url.herokuapp.com';
```

2. **Build and Deploy:**
```bash
cd frontend
npm run build
# Deploy build folder to Netlify/Vercel
```

### Docker Deployment

```dockerfile
# Backend Dockerfile
FROM node:14
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

```dockerfile
# Frontend Dockerfile
FROM node:14 as build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## 🔧 Troubleshooting

### Common Issues and Solutions

#### 1. MongoDB Connection Error
**Problem:** `MongoNetworkError: failed to connect to server`
**Solution:**
- Check if MongoDB is running locally
- Verify connection string in `.env`
- Check network/firewall settings
- For Atlas, whitelist your IP address

#### 2. Socket.io Connection Issues
**Problem:** Real-time messages not working
**Solution:**
- Ensure frontend and backend Socket.io versions match
- Check CORS configuration in backend
- Verify WebSocket support in deployment environment

#### 3. JWT Authentication Errors
**Problem:** `JsonWebTokenError: invalid signature`
**Solution:**
- Ensure JWT_SECRET is same in all environments
- Check token expiry settings
- Clear localStorage and re-login

#### 4. Frontend Build Errors
**Problem:** `Error: error:0308010C:digital envelope routines::unsupported`
**Solution:**
- Use Node.js version 14.x
- Or add `--openssl-legacy-provider` flag to scripts

#### 5. CORS Errors
**Problem:** `Access to XMLHttpRequest blocked by CORS policy`
**Solution:**
- Check CORS configuration in `server.js`
- Ensure correct frontend URL in CORS settings
- Use proxy in `package.json` for development

### Debug Commands

```bash
# Check Node version
node -v

# Check MongoDB connection
mongosh "your_connection_string"

# Test backend API
curl http://localhost:5000/api/user

# Check port usage
netstat -an | grep 5000

# View backend logs
npm run dev

# Clear npm cache
npm cache clean --force
```

## 🤝 Contributing

We welcome contributions to Talkative! Please follow these steps:

### How to Contribute

1. **Fork the repository**
```bash
git clone https://github.com/yourusername/talkative-chat-app.git
```

2. **Create a feature branch**
```bash
git checkout -b feature/amazing-feature
```

3. **Make your changes**
- Follow existing code style
- Write meaningful commit messages
- Add tests if applicable
- Update documentation

4. **Commit your changes**
```bash
git add .
git commit -m "Add: amazing feature description"
```

5. **Push to your fork**
```bash
git push origin feature/amazing-feature
```

6. **Open a Pull Request**
- Describe your changes
- Reference any related issues
- Wait for review

### Contribution Guidelines

- **Code Style:** Follow existing patterns
- **Commits:** Use semantic commit messages
- **Testing:** Ensure all tests pass
- **Documentation:** Update README if needed
- **Issues:** Check existing issues before creating new ones

### Development Workflow

1. Pick an issue or create one
2. Fork and clone the repository
3. Create a feature branch
4. Make changes and test
5. Submit a pull request
6. Address review feedback

## 📄 License

This project is licensed under the ISC License - see below for details:

```
ISC License

Copyright (c) 2024 Anjali

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

## 👤 Author

**Anjali**

- GitHub: [@yourgithub](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourusername)
- Email: your.email@example.com

## 🙏 Acknowledgments

- **Original Inspiration:** Modern chat applications like WhatsApp and Slack
- **Learning Resources:**
  - [MERN Stack Tutorial](https://www.mongodb.com/mern-stack)
  - [Socket.io Documentation](https://socket.io/docs/)
  - [Chakra UI Components](https://chakra-ui.com/)
  - [JWT Authentication Guide](https://jwt.io/introduction)

- **Special Thanks:**
  - The open-source community
  - Contributors and testers
  - Tutorial creators and educators

## 📊 Project Status

Current Version: **1.0.0**

### Completed Features ✅
- User authentication
- Real-time messaging
- Group chat functionality
- Responsive UI
- Search functionality

### Upcoming Features 🚀
- File sharing
- Voice/video calls
- Message encryption
- Dark mode
- Message reactions
- Read receipts
- Online/offline status
- Message search
- User blocking
- Push notifications

## 📞 Support

For support, please:
1. Check the [Troubleshooting](#-troubleshooting) section
2. Search existing [GitHub Issues](https://github.com/yourusername/talkative-chat-app/issues)
3. Create a new issue with detailed information
4. Contact the author via email

---

<div align="center">

  Made with ❤️ by Anjali

  ⭐ Star this repository if you find it helpful!

</div>