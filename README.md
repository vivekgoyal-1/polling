# Live Polling System

This is a basic live‑polling app intended for classroom use. Teachers can post
questions, students can answer them in real time, and everyone sees the results
right away. The back end is a small Node/Express server talking to MongoDB; the
front end is a React app served with Vite. It uses Socket.IO so updates happen
immediately.

## Getting started

You need Node and MongoDB. Clone the repo, then:

- **Backend**
  ```bash
  cd backend
  npm install
  # create a .env file with MONGODB_URI and PORT (e.g. 5000)
  npm start
  ```
  That will start the server and listen on the port you chose.

- **Frontend**
  ```bash
  cd frontend
  npm install
  # create a .env with VITE_BACKEND_URI and VITE_SOCKET_URL
  npm run dev
  ```
  Vite will launch the React app in your browser.

## How to use it

With both parts running, open the front‑end address. Choose whether you’re the
teacher or a student. Teachers type a question, add options and hit “ask”.
Students pick their name, wait for the question, and click an answer. The timer
counts down for everyone, and results update as soon as votes come in.

If someone refreshes or joins late, the current question and remaining time are
fed from the server, so they don’t miss anything.

There’s also a history page showing past polls and totals – that just reads from
the database.

## Configuring

The only values you’ll need to tweak are in `.env` files: where MongoDB lives,
and what URL the front end should talk to. `VITE_BACKEND_URI` and
`VITE_SOCKET_URL` point to the same host (the Node server), and the backend uses
`MONGODB_URI` and `PORT`.

That’s pretty much it. Run the two servers, open the UI, and start polling.
