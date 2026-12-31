# Gestion Restaurant

Restaurant management project with a React front end and an Express/Mongoose backend.

## Tech stack

- React 18 and Create React App
- Node.js, Express and Mongoose
- MongoDB

## Local setup

1. Install Node.js and start a MongoDB instance.
2. Install dependencies: `npm ci`.
3. Create a local `.env` file using the variables below. Keep this file out of Git.

```dotenv
NODE_PORT=5000
DB_URI=mongodb://127.0.0.1:27017/gestion_restaurant
```

4. Start the backend with `node app.js`. In a second terminal, start the React app with `npm start`. Adjust the API configuration if your backend uses a different port.

## Scripts

- `npm start` — start the React development server
- `npm test` — run the React test suite
- `npm run build` — build the front end

## Security

Do not commit real credentials or `.env` files. Rotate any credentials that have previously been committed.

## Status

Development project; the local setup has not yet been verified end to end.
