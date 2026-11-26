# Mini Message Board

A simple message board built with Node.js, Express, and EJS. Users can read messages, post new ones, and open any message to see its details.

This project is part of [The Odin Project](https://www.theodinproject.com/) Node.js course.

## Live Demo

Available at: **https://mini-message-board-4ver.onrender.com**

> Hosted on Render's free plan, so the app sleeps after a period of inactivity. The first visit may take a little while to load.

## Features

- View all messages with the author, text, and date added
- Add a new message through a form
- Open a message to see its full details
- Friendly "Message not found" response for invalid message links

## Tech Stack

- [Node.js](https://nodejs.org/)
- [Express](https://expressjs.com/)
- [EJS](https://ejs.co/) for templating

## Routes

| Method | Route            | Description                              |
| ------ | ---------------- | ---------------------------------------- |
| GET    | `/`              | Show all messages                        |
| GET    | `/new`           | Show the new message form                |
| POST   | `/new`           | Save a new message, then redirect to `/` |
| GET    | `/messages/:id`  | Show the details of one message          |

## Project Structure

```
mini-message-board/
├── app.js
├── routes/
│   └── indexRouter.js
├── views/
│   ├── index.ejs
│   ├── form.ejs
│   └── message.ejs
├── public/
│   └── styles.css
├── package.json
└── README.md
```

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Vimaya353/mini-message-board.git
   cd mini-message-board
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the server:

   ```bash
   npm start
   ```

   Or use nodemon for auto-restart during development:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Notes

Messages are stored in an in-memory array, so they reset whenever the server restarts or redeploys. A database will be added in a later lesson.

## What I Learned

- Setting up an Express app with EJS templates
- Handling GET and POST routes
- Parsing form data with `express.urlencoded()`
- Using route parameters (`/messages/:id`)
- The Post/Redirect/Get pattern
- Deploying a Node app to a hosting provider
