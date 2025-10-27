# Skillspark - Micro-Learning Platform

A bite-sized learning platform where users can learn new skills in 5-10 minute sessions.

## Features

- **Micro-Lessons**: 5-10 minute focused learning sessions
- **Adaptive Learning**: AI-powered difficulty adjustment
- **Spaced Repetition**: Optimized review schedules
- **Multi-Format Content**: Video, audio, interactive, text
- **Offline Mode**: Download lessons for offline learning
- **Progress Tracking**: Visual learning paths and achievements
- **Social Learning**: Peer tutoring and study groups
- **Gamification**: Points, badges, streaks, leaderboards

## Tech Stack

### Frontend
- React 18 with TypeScript
- Progressive Web App (PWA)
- Service Workers for offline capability
- Responsive design for mobile-first experience

### Backend
- Node.js with Express
- PostgreSQL for user data
- MongoDB for content management
- JWT authentication
- RESTful API

### Infrastructure
- CDN for video content delivery
- Analytics and learning behavior tracking
- Cross-platform compatibility

## Getting Started

1. Install dependencies:
```bash
npm run install-all
```

2. Set up environment variables:
```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

3. Start development servers:
```bash
npm run dev
```

## Project Structure

```
skillspark/
├── client/          # React frontend
├── server/          # Node.js backend
├── shared/          # Shared utilities and types
└── docs/           # Documentation
```

## License

MIT License - see LICENSE file for details
