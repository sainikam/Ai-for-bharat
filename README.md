# Sahaayak - AI-Powered Community Assistant

A voice-first community assistant that helps users access public information, government schemes, scholarships, and educational resources in local Indian languages.

## Features

- 🎤 Voice-first interface with multilingual support
- 📱 Progressive Web App for low-bandwidth environments
- 🏛️ Government schemes and scholarship information
- 📚 Educational resource recommendations
- 🌐 Support for major Indian languages (Hindi, Tamil, Telugu, Bengali, etc.)
- 📊 Offline-capable with data synchronization
- ♿ Accessibility-focused design

## Tech Stack

- **Frontend**: React with PWA capabilities
- **Backend**: Node.js with Express
- **AI/NLP**: OpenAI API with custom prompts for Indian context
- **Voice**: Web Speech API + Speech Synthesis
- **Database**: MongoDB for schemes/resources data
- **Deployment**: Docker containers

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Project Structure

```
sahaayak/
├── frontend/          # React PWA frontend
├── backend/           # Node.js API server
├── ai-service/        # AI processing service
├── data/             # Government schemes and resources data
├── docs/             # Documentation
└── deployment/       # Docker and deployment configs
```