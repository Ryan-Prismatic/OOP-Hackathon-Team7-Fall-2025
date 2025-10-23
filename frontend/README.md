# Insurance PDF Upload - Frontend

React frontend for uploading insurance plan PDFs.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

The app will run on `http://localhost:3000`

## Features

- Drag-and-drop PDF file selection
- Client-side file validation (PDF format, 10MB size limit)
- Real-time upload progress
- View list of uploaded files
- Responsive design
- Modern, clean UI

## Building for Production

```bash
npm run build
```

This creates an optimized production build in the `build/` folder.

## Environment

The frontend is configured to proxy API requests to `http://localhost:5000` (backend server).
