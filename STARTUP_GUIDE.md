# 🚀 AgriVerse AI Mentor - Complete Setup Guide

This guide will help you set up the complete AgriVerse AI Mentor system with both frontend and backend components.

## 📋 Prerequisites

- **Node.js 18+** - [Download here](https://nodejs.org/)
- **npm or yarn** - Package manager
- **OpenAI API Key** - [Get one here](https://platform.openai.com/api-keys)
- **Git** - For version control

## 🏗️ Project Structure

```
project/
├── src/                    # Frontend React application
│   ├── pages/             # Application pages
│   │   └── AIMentor.tsx   # AI Mentor page (enhanced)
│   ├── services/          # API services
│   │   └── aiMentorService.ts  # Backend integration
│   └── ...
├── backend/               # Backend API server
│   ├── routes/           # API routes
│   ├── middleware/       # Express middleware
│   ├── services/         # Business logic
│   └── server.js         # Main server file
└── ...
```

## 🛠️ Installation Steps

### 1. Clone and Setup Frontend

```bash
# Navigate to project directory
cd project

# Install frontend dependencies
npm install

# Copy environment file
cp env.example .env

# Edit .env file with your settings
# VITE_API_BASE_URL=http://localhost:3001/api
```

### 2. Setup Backend

```bash
# Navigate to backend directory
cd backend

# Install backend dependencies
npm install

# Copy environment file
cp env.example .env

# Edit .env file with your OpenAI API key
# OPENAI_API_KEY=your_actual_openai_api_key_here
```

### 3. Configure Environment Variables

#### Frontend (.env)
```env
VITE_API_BASE_URL=http://localhost:3001/api
VITE_APP_NAME=AgriVerse
VITE_APP_VERSION=1.0.0
VITE_DEV_MODE=true
```

#### Backend (.env)
```env
OPENAI_API_KEY=sk-your-actual-openai-api-key-here
PORT=3001
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

## 🚀 Running the Application

### Option 1: Manual Start (Recommended for Development)

#### Terminal 1 - Backend Server
```bash
cd project/backend
npm run dev
# Server will start on http://localhost:3001
```

#### Terminal 2 - Frontend Application
```bash
cd project
npm run dev
# Frontend will start on http://localhost:5173
```

### Option 2: Using Startup Scripts

#### Backend with Auto-setup
```bash
cd project/backend
node start.js
# This will check environment and start the server
```

## 🧪 Testing the Setup

### 1. Check Backend Health
```bash
curl http://localhost:3001/health
```

Expected response:
```json
{
  "status": "healthy",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "uptime": 123.456,
  "environment": "development"
}
```

### 2. Test AI Mentor API
```bash
curl -X POST http://localhost:3001/api/ai-mentor/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer demo-token" \
  -d '{
    "message": "Hello, how can I improve my farm?",
    "gameState": {
      "sustainabilityScore": 75,
      "day": 15,
      "season": "spring",
      "money": 1000,
      "water": 500,
      "fertilizer": 200,
      "fields": []
    },
    "nasaData": {
      "soilMoisture": 60,
      "temperature": 22,
      "precipitation": 10,
      "cloudCover": 30,
      "vegetationHealth": 85
    }
  }'
```

### 3. Access Frontend
Open your browser and go to: `http://localhost:5173`

Navigate to the AI Mentor page and test the chat functionality.

## 🔧 Configuration Options

### Backend Configuration

#### Rate Limiting
```env
RATE_LIMIT_WINDOW_MS=900000    # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100    # 100 requests per window
```

#### CORS Settings
```env
FRONTEND_URL=http://localhost:5173  # Allowed frontend URL
```

#### OpenAI Settings
```env
OPENAI_API_KEY=sk-your-key-here
# The backend uses GPT-4 by default
# You can modify the model in routes/aiMentor.js
```

### Frontend Configuration

#### API Endpoint
```env
VITE_API_BASE_URL=http://localhost:3001/api
# Change this for production deployment
```

#### Debug Mode
```env
VITE_DEV_MODE=true
VITE_DEBUG_LOGGING=false
```

## 🐛 Troubleshooting

### Common Issues

#### 1. Backend Won't Start
```bash
# Check if port 3001 is available
lsof -i :3001

# Check environment variables
cd backend
cat .env

# Check logs
tail -f logs/error.log
```

#### 2. Frontend Can't Connect to Backend
```bash
# Check if backend is running
curl http://localhost:3001/health

# Check CORS settings in backend/.env
FRONTEND_URL=http://localhost:5173

# Check frontend API URL in project/.env
VITE_API_BASE_URL=http://localhost:3001/api
```

#### 3. OpenAI API Errors
```bash
# Check API key format
# Should start with 'sk-'

# Check API key validity
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer YOUR_API_KEY"

# Check account credits
# Visit https://platform.openai.com/usage
```

#### 4. Missing Dependencies
```bash
# Frontend
cd project
rm -rf node_modules package-lock.json
npm install

# Backend
cd backend
rm -rf node_modules package-lock.json
npm install
```

### Debug Mode

#### Enable Backend Debug Logging
```env
NODE_ENV=development
```

#### Enable Frontend Debug Logging
```env
VITE_DEBUG_LOGGING=true
```

## 📊 Monitoring

### Backend Logs
```bash
# Real-time logs
tail -f backend/logs/combined.log

# Error logs only
tail -f backend/logs/error.log

# AI Mentor specific logs
tail -f backend/logs/ai-mentor.log
```

### Health Checks
- Backend: `http://localhost:3001/health`
- AI Service: `http://localhost:3001/api/ai-mentor/health`
- NASA Service: `http://localhost:3001/api/nasa-data/health`

## 🚀 Production Deployment

### Backend Deployment
1. Set `NODE_ENV=production`
2. Use a process manager like PM2
3. Set up reverse proxy (nginx)
4. Configure SSL certificates
5. Set up monitoring and logging

### Frontend Deployment
1. Build the application: `npm run build`
2. Deploy to static hosting (Vercel, Netlify, etc.)
3. Update `VITE_API_BASE_URL` to production backend URL
4. Configure environment variables in hosting platform

## 🔐 Security Considerations

### Development
- Use demo tokens for testing
- API keys are in .env files (not committed)
- CORS is configured for localhost

### Production
- Use proper JWT authentication
- Store API keys securely
- Configure proper CORS origins
- Enable rate limiting
- Use HTTPS
- Set up monitoring and alerting

## 📚 API Documentation

Once the backend is running, visit:
- `http://localhost:3001/api` - API overview
- `http://localhost:3001/health` - Health status

## 🆘 Getting Help

1. Check the logs in `backend/logs/`
2. Verify environment variables
3. Test API endpoints manually
4. Check OpenAI API status
5. Review this guide for common issues

## 🎉 Success!

If everything is working correctly, you should see:
- ✅ Backend server running on port 3001
- ✅ Frontend application running on port 5173
- ✅ AI Mentor page loads and shows "AI Service Online"
- ✅ Chat functionality works with real AI responses
- ✅ Connection status indicator shows green

Happy farming with AI! 🌱🤖
