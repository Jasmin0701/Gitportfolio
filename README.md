# PortfolioHub

Full-stack web application where developers can automatically generate their own portfolio websites.

## Technologies

- **Frontend:** Next.js, React, Tailwind CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Authentication:** JWT

## Structure

```
frontend/   # Next.js app
backend/    # Express API
```

## Setup

### Backend

```sh
cd backend
npm install
# copy .env.example to .env and update keys
# ensure MongoDB is running locally or provide MONGO_URI for Atlas
node index.js
```

> The server listens on port 5000. You can test with `curl http://localhost:5000` and interact with the `/api` routes once the database is connected.

### Frontend

```sh
cd frontend
npm install
npm run dev  # starts on http://localhost:3000
```

## Deployment

- Frontend: deploy to Vercel
- Backend: deploy to Render

## Features (planned)

- JWT authentication
- User profile management
- Dashboard to edit portfolio
- Public portfolio pages at `/username`

## Next Steps

Continue implementation of routes, models, and UI components.
