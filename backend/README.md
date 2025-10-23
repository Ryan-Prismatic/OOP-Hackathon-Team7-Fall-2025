# Insurance PDF Upload - Backend

Backend API for uploading and managing insurance plan PDFs.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file (copy from `.env.example`):
```bash
cp .env.example .env
```

3. Start the server:
```bash
# Development mode with auto-reload
npm run dev

# Production mode
npm start
```

The server will run on `http://localhost:5000`

## API Endpoints

### POST /api/upload
Upload an insurance plan PDF

**Form Data:**
- `insurancePdf`: PDF file (max 10MB)

**Response:**
```json
{
  "message": "Insurance plan uploaded successfully!",
  "file": {
    "filename": "insurance-plan-1234567890-123456789.pdf",
    "originalName": "my-insurance.pdf",
    "size": 1024000,
    "uploadDate": "2025-10-23T12:00:00.000Z",
    "path": "/path/to/uploads/..."
  }
}
```

### GET /api/files
Get list of all uploaded files

**Response:**
```json
{
  "files": [
    {
      "filename": "insurance-plan-1234567890-123456789.pdf",
      "size": 1024000,
      "uploadDate": "2025-10-23T12:00:00.000Z"
    }
  ]
}
```

## Features

- PDF file validation
- 10MB file size limit
- Unique filename generation
- CORS enabled for frontend integration
- Error handling
