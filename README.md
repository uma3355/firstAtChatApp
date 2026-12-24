# firstAtChatApp

A real-time chat application built with Node.js, Express, WebSocket, and MongoDB.

## Tech Stack

- **Backend**: Node.js, Express.js
- **Real-time Communication**: WebSocket (ws library)
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: Simple username/password (stored in plaintext - for demo purposes only)

## Features

- User signup and login
- Real-time messaging via WebSocket
- Message delivery status (sent/delivered)
- Conversation history
- Unread message tracking
- Offline message delivery when user reconnects

## Prerequisites

- Node.js 18.x or higher
- MongoDB database (MongoDB Atlas recommended)

## Environment Variables

Copy `.env.example` to `.env` and configure:

```bash
cp .env.example .env
```

| Variable | Description | Required |
|----------|-------------|----------|
| `PORT` | Server port (default: 8080) | No |
| `MONGODB_URI` | MongoDB connection string | Yes |
| `CORS_ORIGIN` | Allowed CORS origins (default: *) | No |

## Installation

```bash
# Install dependencies
npm install

# Start the server
npm start

# Or for development
npm run dev
```

## API Endpoints

### REST API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users/signup` | Register a new user |
| POST | `/api/users/login` | Login with username/password |
| GET | `/api/users/users` | Get all users |
| GET | `/api/conversations/user/:userId` | Get user's conversations with messages |

### WebSocket API

Connect to `ws://localhost:8080` (or your deployed URL)

**Initialize connection:**
```json
{
  "type": "init",
  "user_id": "<user_id>"
}
```

**Send message:**
```json
{
  "type": "chat_message",
  "sender_id": "<sender_id>",
  "recipient_id": "<recipient_id>",
  "content": "Hello!"
}
```

## Deployment

### Important: WebSocket Limitations

This application uses WebSocket for real-time communication, which requires persistent connections. **Vercel does not support WebSocket connections** in serverless functions.

### Recommended Platforms

1. **Railway** (recommended for simplicity)
   - Connect your GitHub repo
   - Set environment variables in Railway dashboard
   - Automatic deployments on push

2. **Render**
   - Create a "Web Service"
   - Set build command: `npm install`
   - Set start command: `npm start`
   - Add environment variables

3. **Heroku**
   - Use Heroku CLI or GitHub integration
   - Set config vars for environment variables

4. **DigitalOcean App Platform**
   - Connect GitHub repo
   - Configure as Web Service
   - Set environment variables

5. **Self-hosted / VPS**
   - Use PM2 for process management
   - Set up reverse proxy with Nginx

### Environment Variables for Production

Make sure to set these in your hosting platform:

```
MONGODB_URI=your_mongodb_connection_string
CORS_ORIGIN=https://your-frontend-domain.com
PORT=8080
```

## Security Notes

⚠️ **For Production Use:**
- Implement proper password hashing (bcrypt recommended)
- Add JWT authentication
- Use HTTPS in production
- Secure WebSocket connections (wss://)
- Implement rate limiting
- Validate and sanitize all inputs

## License

ISC
