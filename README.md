# 🎓 SkillSwap

> **Democratizing Professional Development Through Peer-to-Peer Learning**

SkillSwap is a full-stack, production-ready skill-sharing platform designed to bridge the gap between knowledge seekers and subject matter experts. The platform enables seamless peer learning, real-time mentorship, and AI-powered education at scale.

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg?style=flat-square)](https://github.com/iam-spoorthy/SkillSwap)
[![License](https://img.shields.io/badge/license-MIT-green.svg?style=flat-square)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D16.0.0-brightgreen?style=flat-square)](https://nodejs.org)
[![React](https://img.shields.io/badge/react-19%2B-blue?style=flat-square)](https://react.dev)
[![MongoDB](https://img.shields.io/badge/mongodb-latest-green?style=flat-square)](https://www.mongodb.com)

---

## 🎯 Project Overview

SkillSwap addresses a critical market need: **connecting learners with qualified mentors efficiently and affordably**. The platform leverages modern web technologies to deliver a scalable, user-centric experience that increases learning accessibility while monetizing expert knowledge.

### Key Metrics
- **Real-time Collaboration** - Live video sessions, chat, and resource sharing
- **AI-Enhanced Learning** - Intelligent tutoring system with 24/7 availability
- **Community-Driven** - Leaderboards, ratings, and achievement badges
- **Scalable Architecture** - Handles concurrent users with real-time sync

---

## 💼 Core Capabilities

### Learning & Mentorship
- **Smart Mentor Discovery** - AI-powered matching based on skill requirements and availability
- **Flexible Session Management** - Calendar integration, rescheduling, and session history
- **Quality Assurance** - Comprehensive rating system and mentor credibility scoring

### Intelligent Features
- **AI Tutor Integration** - Google Gemini-powered assistance for 24/7 learning support
- **Voice-Enabled Learning** - Interactive sessions with Vapi AI agents
- **Real-time Notifications** - WebSocket-based updates for engagement

### User Experience
- **Responsive Design** - Optimized for desktop and mobile platforms
- **Frictionless Onboarding** - Multi-step registration with skill profiling
- **Progress Tracking** - Learning analytics and performance insights

---

## 🏢 Technology Architecture

### Frontend Stack
- **React 19** - Modern component-based architecture with hooks
- **Vite** - Lightning-fast build pipeline with HMR
- **Tailwind CSS** - Utility-first styling for rapid UI development
- **State Management** - Zustand for predictable, minimal state handling
- **Real-time Communication** - Socket.io client for live updates
- **WebRTC** - PeerJS for peer-to-peer video communication

### Backend Stack
- **Node.js + Express** - High-performance API server
- **MongoDB Atlas** - Scalable document database with managed backups
- **Socket.io** - Real-time bidirectional communication layer
- **JWT Authentication** - Stateless, secure session management
- **External Integrations** - Google Gemini API, Twilio, Vapi

### Infrastructure
- **Frontend Deployment** - Vercel (Edge caching, automatic CI/CD)
- **Backend Scalability** - Containerized Node.js with horizontal scaling support
- **Database** - MongoDB Atlas (automatic sharding, 99.99% SLA)
- **Real-time** - Socket.io with Redis adapter for multi-node clustering

---

## 🚀 Getting Started

### Prerequisites
- Node.js v16+ (v20+ recommended)
- npm/yarn package manager
- MongoDB Atlas account
- Git

### Installation

```bash
# Clone and navigate
git clone https://github.com/iam-spoorthy/SkillSwap.git
cd SkillSwap
npm install

# Backend setup
cd server && npm install
# Create .env with required variables (see Configuration section)
npm run dev  # Runs on http://localhost:5001

# Frontend setup (new terminal)
cd client && npm install
npm run dev  # Runs on http://localhost:5173

# Run concurrently from root
npm run dev
```

### Configuration

Create `server/.env`:
```env
PORT=5001
MONGO_URL=mongodb+srv://username:password@cluster.mongodb.net
JWT_SECRET=your_secret_key
JWT_EXPIRE=30d
GEMINI_API_KEY=your_gemini_key
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=app_specific_password
NODE_ENV=development
```

Create `client/.env.local`:
```env
VITE_API_URL=http://localhost:5001
VITE_SOCKET_URL=http://localhost:5001
```

---

## 📁 Project Structure

```
SkillSwap/
├── client/                    # React Frontend
│   ├── src/
│   │   ├── components/       # Reusable UI & feature components
│   │   ├── pages/            # Route-level pages
│   │   ├── services/         # API client & integrations
│   │   ├── store/            # Global state (Zustand)
│   │   ├── hooks/            # Custom React hooks
│   │   └── utils/            # Helpers & utilities
│   └── package.json
│
├── server/                    # Node.js Backend
│   ├── controllers/          # Business logic
│   ├── models/               # MongoDB schemas
│   ├── routes/               # API route definitions
│   ├── middleware/           # Auth, error handling
│   ├── services/             # External service integration
│   └── socket/               # Real-time event handlers
│
└── package.json              # Monorepo configuration
```

---

## 🔒 Security & Performance

### Security Measures
- **JWT-based Authentication** - Stateless, scalable auth mechanism
- **Password Hashing** - Industry-standard bcryptjs implementation
- **CORS Protection** - Strict origin validation and whitelist enforcement
- **Input Validation** - Server-side sanitization and schema validation
- **Environment Isolation** - Secrets management via environment variables
- **HTTPS Ready** - SSL/TLS support for production deployments

### Performance Optimizations
- **Code Splitting** - Dynamic imports for reduced initial bundle size
- **Caching Strategy** - Browser and CDN caching for static assets
- **Database Indexing** - Optimized queries with proper MongoDB indexes
- **Real-time Optimization** - WebSocket event batching and throttling
- **API Response Caching** - Implemented where applicable

---

## 📊 Key Features Deep Dive

### Mentor Matching Engine
Intelligent algorithm matching learners with qualified mentors based on:
- Skill compatibility and expertise level
- Geographic location and timezone alignment
- Availability and scheduling preferences
- Historical rating and success metrics

### Session Management System
Comprehensive workflow covering:
- Real-time availability synchronization across users
- Automated scheduling with timezone support
- Session reminder notifications via email
- Post-session rating and feedback collection

### Real-time Communication
WebSocket-based infrastructure enabling:
- Instant session status updates
- Live notification delivery
- Peer-to-peer video/audio streaming
- Chat integration during sessions

---

## 🌐 Deployment

### Frontend (Vercel)
```bash
cd client && vercel deploy
```
- Automatic deployments on git push
- Edge function support
- Global CDN distribution

### Backend (Recommended: Railway/Render)
```bash
# Push to Railway
railway up
```
- Container-based deployment
- Automatic scaling based on load
- Environment variable management

### Database
1. Create MongoDB Atlas cluster
2. Configure Network Access with production IPs
3. Set `MONGO_URL` in backend environment variables
4. Enable automatic backups and monitoring

---

## 🧪 Code Quality

```bash
# Linting
npm run lint

# Code formatting
npm run format

# Type checking (if applicable)
npm run type-check
```

---

## 🤝 Development Best Practices

- **Modular Architecture** - Separation of concerns across components and services
- **RESTful API Design** - Consistent endpoint naming and response formats
- **Error Handling** - Comprehensive error middleware and user-facing messages
- **Logging** - Structured logging for debugging and monitoring
- **Documentation** - Self-documenting code with meaningful variable names

---

## 📈 Scalability Considerations

- **Horizontal Scaling** - Stateless backend allows easy scaling
- **Database Optimization** - MongoDB Atlas handles sharding and replication
- **Load Balancing** - WebSocket support with sticky sessions for real-time features
- **Caching Layer** - Redis integration for session and data caching
- **CDN Integration** - Static assets served through global edge network

---

## 🐛 Troubleshooting

### API Returns 503 Service Unavailable
**Cause**: Database connection unavailable  
**Solution**: 
1. Verify MongoDB Atlas IP whitelist includes your current IP
2. Confirm `MONGO_URL` environment variable is correct
3. Restart backend server

### CORS Errors
**Cause**: Frontend origin not whitelisted on backend  
**Solution**: 
1. Check `CLIENT_URL` environment variable
2. Verify origin is in CORS whitelist in `server.js`

---

## 📄 License

MIT License - See [LICENSE](LICENSE) file

---

## 👤 Author

**Spooorthy Madasu**
- GitHub: [@iam-spoorthy](https://github.com/iam-spoorthy)
- Email: [spoorthymadasu@gmail.com](mailto:spoorthymadasu@gmail.com)

---

## 🎯 Future Enhancements

- Payment processing integration (Stripe/Razorpay)
- Advanced analytics and reporting dashboard
- Mobile application (React Native)
- Group learning sessions and workshops
- Certification and badge system
- Enhanced AI personalization engine

---

<div align="center">

**Enterprise-grade peer learning platform built with modern technologies**

</div>
