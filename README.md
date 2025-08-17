# Node.js Express Image Upload Server

A simple Node.js Express server for uploading images to your local system.

## Setup Instructions

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the server:**
   ```bash
   npm start
   ```
   Or for development with auto-restart:
   ```bash
   npm run dev
   ```

3. **Access the application:**
   Open your browser and go to: `http://localhost:3000`

## How it works

- Upload images through the web interface
- Images are saved to the `uploads/` folder
- Supported formats: JPEG, JPG, PNG, GIF, WebP
- Maximum file size: 5MB

## Project Structure
```
├── server.js          # Main server file
├── package.json       # Dependencies and scripts
├── public/            # Static files
│   └── index.html    # Upload interface
├── uploads/          # Uploaded images (created automatically)
└── README.md         # This file
```

## API Endpoints

- `GET /` - Serves the upload interface
- `POST /upload` - Upload image endpoint
