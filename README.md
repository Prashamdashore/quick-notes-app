
# Quick Notes – Full Stack Notes Application

A simple full-stack Notes Application built as part of the Workora Full Stack Development Internship Task 1.

**Live App:** Coming soon – deployment pending.

## Features

- Add notes with a maximum of 500 characters.
- Display the newest notes first.
- Delete existing notes.
- Store notes in a JSON file.
- Update the notes list without reloading the page.
- Display helpful error messages.
- Responsive design for mobile and desktop devices.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Node.js
- Express.js
- REST API
- JSON file storage

## Installation and Setup

1. Install Node.js 20 or newer.
2. Clone this repository.
3. Open the project folder in the terminal.
4. Install dependencies:

   `npm install`

5. Start the development server:

   `npm run dev`

6. Open `http://localhost:3000` in your browser.

## API Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/notes` | Fetch all notes |
| POST | `/api/notes` | Create a new note |
| DELETE | `/api/notes/:id` | Delete a note |

### POST Request Example

`{ "text": "My first note" }`

- Successful creation: `201`
- Invalid note: `400`
- Successful deletion: `204`
- Note not found: `404`

API errors are returned in JSON format.

## Testing

Run the API test checker while the server is running:

`npm run check`

**API Test Result:** 11 out of 11 checks passed.

Manual testing performed:
- Adding and deleting notes.
- Checking empty note validation.
- Checking the 500-character limit.
- Checking note persistence after page refresh.
- Checking responsive layout on mobile and desktop.

## What I Learned

While building this project, I learned how a frontend communicates with a backend using REST APIs and JavaScript fetch(). I also practised Express.js, JSON file storage, input validation, and error handling. Debugging the event listeners helped me understand how duplicate event handlers can cause unexpected behaviour.