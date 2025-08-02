# Match-App

This is a full-stack application consisting of a backend and a frontend.

## Backend

The backend is built with [NestJS](https://nestjs.com/), a progressive Node.js framework for building efficient and scalable server-side applications. It provides RESTful APIs and handles the business logic of the application.

### Backend APIs

The backend provides the following API endpoints:

#### Match Endpoints (`/matches`)
- `POST /matches/start` - Start a new cricket match
- `GET /matches` - Get all matches
- `GET /matches/:id` - Get specific match details
- `POST /matches/:id/commentary` - Add commentary to a match
- `GET /matches/:id/commentary/latest` - Get latest commentary for a match
- `POST /matches/:id/pause` - Pause an ongoing match
- `POST /matches/:id/resume` - Resume a paused match

#### WebSocket Events
- Real-time match updates via Socket.IO
- `joinMatch` - Join a match room for live updates
- `leaveMatch` - Leave a match room
- `commentaryUpdate` - Receive new commentary updates
- `matchUpdate` - Receive match state updates

### Backend Setup

1. Navigate to the backend directory:

```bash
cd backend
```

2. Install dependencies:

```bash
npm install
```

3. Run the backend server in development mode:

```bash
npm run start:dev
```

You can also run the backend in production mode with:

```bash
npm run start:prod
```

## Frontend

The frontend is built with [Next.js](https://nextjs.org/), a React framework for building fast and user-friendly web applications. It provides the user interface and interacts with the backend APIs.

### Frontend Pages

The application includes the following pages:

#### Home Page (`/`)
- Landing page with hero section
- Overview of recent matches
- Navigation to other sections

#### All Matches Page (`/matches`)
- List view of all cricket matches
- Match status indicators (ongoing, paused, completed)
- Team scores and basic match information
- Button to create new matches
- Click to view individual match details

#### Create Match Page (`/matches/create`)
- Form to create a new cricket match
- Team setup (names and players)
- Match configuration (overs, venue)
- Input validation and error handling

#### Match Detail Page (`/matches/[matchId]`)
- Live match details and scores
- Real-time commentary updates via WebSocket
- Match control buttons (pause/resume)
- Commentary form for adding new entries
- Live scoreboard with current over information

### Frontend Setup

1. Navigate to the frontend directory:

```bash
cd frontend
```

2. Install dependencies:

```bash
npm install
```

3. Run the frontend development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the frontend.

## Prerequisites

- [Node.js](https://nodejs.org/) (version 16 or higher recommended)
- npm or yarn package manager

---
