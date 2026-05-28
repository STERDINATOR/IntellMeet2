# IntellMeet2

A modern web application with separate frontend and backend architecture.

## Project Structure

```
IntellMeet2/
├── frontend/          - Frontend application
├── backend/           - Node.js/Express backend server
├── README.md          - Project documentation
└── .gitignore         - Git ignore rules
```

## Frontend

Located in the `frontend/` directory.

## Backend

Located in the `backend/` directory with the following structure:

- `config/` - Configuration files
- `controllers/` - Request handlers
- `middleware/` - Custom middleware
- `models/` - Database models
- `routes/` - API routes
- `socket/` - WebSocket handlers

### Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file and configure environment variables

4. Start the server:
   ```bash
   npm run dev
   ```

## Getting Started

1. Clone the repository
2. Set up the frontend and backend according to their respective README files
3. Ensure both frontend and backend are running on their configured ports

## License

MIT
