# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Zoom Apps JavaScript Sample application that will be transformed into a Zoom Mindfulness Bell app. Currently, it contains the base Zoom Apps SDK integration with OAuth authentication and session management.

## Documentation Reference

The file `docs.md` contains links to relevant Zoom API and SDK documentation. Check this file when you need to:
- Look up Zoom API endpoints and parameters
- Find SDK methods and event handlers
- Understand Zoom Apps capabilities and limitations
- Reference authentication flows and security requirements

## Development Commands

```bash
# Install dependencies
npm install

# Development mode (runs server with nodemon + rollup watch)
npm run dev

# Production build
npm run build

# Start production server
npm start

# Code quality checks
npm run lint
npm run format
```

## Architecture Overview

### Backend Structure
The backend uses Express.js with a modular architecture:
- **OAuth Flow**: `/server/routes/auth.js` handles Zoom OAuth with PKCE flow
- **API Integration**: `/server/helpers/zoom-api.js` manages Zoom API calls and token exchange
- **Security**: `/server/helpers/cipher.js` decrypts Zoom App Context headers for request validation
- **Session Management**: Cookie-based sessions configured in `/server/session.js`

### Frontend Integration
- Client code in `/public/js/index.js` uses the Zoom Apps SDK
- Build system uses Rollup to bundle SDK and dependencies into `/dist/`
- Supports both ES modules and IIFE formats for browser compatibility

### Key Integration Points
1. **App Launch**: `/` route serves the main app when launched from Zoom
2. **Installation**: `/install` initiates OAuth flow with state parameter
3. **Authorization**: `/auth` callback receives code and exchanges for tokens
4. **Context Validation**: All requests from Zoom include encrypted context headers that must be validated

## Environment Configuration

Required `.env` variables:
```
ZM_CLIENT_ID=your_client_id
ZM_CLIENT_SECRET=your_client_secret
ZM_REDIRECT_URL=https://your-domain.com/auth
SESSION_SECRET=your_session_secret
APP_NAME=MeetingMindfulness
```

## Development Workflow

1. For local development, use ngrok to create HTTPS tunnel: `ngrok http 3000`
2. Update `ZM_REDIRECT_URL` in `.env` with ngrok URL
3. Update redirect URL in Zoom App settings
4. Run `npm run dev` to start development server
5. Install app from Zoom marketplace or test installation URL

## Security Considerations

- All routes validate Zoom App Context headers using `/server/helpers/routing.js`
- PKCE is implemented for OAuth flow security
- CSP headers configured for Zoom Apps requirements in `app.js`
- Session cookies are secure and httpOnly in production

## Future Mindfulness Bell Implementation

When implementing the mindfulness bell feature:
1. Add bell scheduling logic in a new service module
2. Integrate with Zoom meeting events via SDK
3. Store user preferences in session or database
4. Add UI controls in `/public/js/index.js` for bell configuration
5. Consider using Zoom's in-meeting capabilities for bell notifications