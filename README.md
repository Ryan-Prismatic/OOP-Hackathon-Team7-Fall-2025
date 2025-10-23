# Insurance PDF Upload Application

A full-stack web application for uploading and managing insurance plan PDFs. Built for the OOP Hackathon Team 7 - Fall 2025.

## Features

- **PDF Upload**: Secure upload of insurance plan documents
- **File Validation**: Client and server-side validation (PDF format, 10MB max)
- **File Management**: View list of all uploaded insurance plans
- **Modern UI**: Clean, responsive interface with gradient design
- **RESTful API**: Well-structured backend API

## Tech Stack

**Frontend:**
- React 18
- Axios for API calls
- Modern CSS with animations

**Backend:**
- Node.js with Express
- Multer for file uploads
- CORS enabled

## Project Structure

```
OOP-Hackathon-Team7-Fall-2025/
├── backend/
│   ├── server.js          # Express server
│   ├── package.json       # Backend dependencies
│   ├── .env.example       # Environment variables template
│   └── uploads/           # Uploaded PDFs storage (auto-created)
├── frontend/
│   ├── src/
│   │   ├── App.js         # Main React component
│   │   ├── App.css        # Styles
│   │   └── index.js       # React entry point
│   ├── public/
│   │   └── index.html     # HTML template
│   └── package.json       # Frontend dependencies
└── README.md              # This file
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository:**
```bash
git clone <repository-url>
cd OOP-Hackathon-Team7-Fall-2025
```

2. **Set up the backend:**
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

The backend will run on `http://localhost:5000`

3. **Set up the frontend (in a new terminal):**
```bash
cd frontend
npm install
npm start
```

The frontend will run on `http://localhost:3000`

### Quick Start with Both Services

**Terminal 1 - Backend:**
```bash
cd backend && npm install && npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend && npm install && npm start
```

## Usage

1. Open your browser to `http://localhost:3000`
2. Click "Choose PDF File" to select an insurance plan PDF
3. Click "Upload Insurance Plan" to upload
4. View all uploaded files in the list below

## API Documentation

### Endpoints

**POST** `/api/upload`
- Upload an insurance plan PDF
- Form data field: `insurancePdf`
- Max file size: 10MB
- Accepts: PDF files only

**GET** `/api/files`
- Get list of all uploaded files
- Returns: Array of file metadata

**GET** `/`
- API information and available endpoints

See `backend/README.md` for detailed API documentation.

## Development

### Backend Development
```bash
cd backend
npm run dev  # Runs with nodemon for auto-reload
```

### Frontend Development
```bash
cd frontend
npm start  # Runs with hot-reload
```

### Building for Production

**Frontend:**
```bash
cd frontend
npm run build
```

**Backend:**
```bash
cd backend
npm start
```

## Security Features

- File type validation (PDF only)
- File size limits (10MB max)
- Unique filename generation to prevent overwrites
- CORS configuration
- Input sanitization

## Future Enhancements

- User authentication
- File download functionality
- PDF preview
- Database integration for metadata
- Cloud storage (S3, etc.)
- OCR for text extraction
- Insurance plan comparison features

## Team

OOP Hackathon Team 7 - Fall 2025

## License

MIT
