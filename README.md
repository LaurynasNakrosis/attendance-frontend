# AttendEase: frontend

The React frontend for **AttendEase**, a student attendance monitoring system I built as my final-year Computer Science project at Kingston University.

**Backend API:** [attendance-app](https://github.com/LaurynasNakrosis/attendance-app) (Node.js, Express, MySQL)

## What it does

Shows today's lectures, lets staff add and manage lectures through a form, and gives lecturers a view of attendance records loaded from the API.

## Tech stack

React 18 · React Router · Sass · Moment.js · Create React App

## Pages

- **Home:** today's lectures
- **Sign in**
- **Lectures:** list of lectures, with a form to add and edit them
- **Teacher:** attendance records

## Running it locally

Start the [backend](https://github.com/LaurynasNakrosis/attendance-app) first, then:

```bash
npm install
npm start
```

The app opens at http://localhost:3000. The API address is set in `src/components/api/apiURL.js`.
