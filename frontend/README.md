# PRLens Frontend

## Setup Instructions

1. **Install dependencies:**
```bash
npm install --legacy-peer-deps
```

2. **Check `.env`:** the committed `frontend/.env` points the app at the backend:
```
REACT_APP_API_URL=http://localhost:5001
```
(Change 5001 if your backend runs on a different port.)

3. **Start the development server:**
```bash
npm start
```

The app will open at `http://localhost:3000`

## If You Get Errors

**"Module not found":**
```bash
npm install --legacy-peer-deps
```

**Tailwind not working:**
Make sure `tailwind.config.js` and `postcss.config.js` are in the frontend root directory, then restart:
```bash
npm start
```

## Tech Stack

- React 18
- React Router v6
- Axios
- Recharts
- Lucide React (icons)
- Tailwind CSS
