# Desktop Application

A production-ready desktop application built with Next.js (frontend), Electron.js (desktop shell), and Python FastAPI (backend).

## Architecture

- **Frontend**: Next.js 14 with App Router and TypeScript
- **Desktop Shell**: Electron.js
- **Backend**: FastAPI (Python)

## Project Structure

```
.
├── frontend/          # Next.js application
│   ├── app/          # App Router pages
│   └── package.json
├── electron/          # Electron main process
│   ├── main.js       # Main process entry point
│   └── preload.js    # Preload script for secure context
├── backend/          # FastAPI backend
│   ├── backend/      # Main backend package
│   │   ├── main.py   # FastAPI app entry point
│   │   └── routers/  # API routers
│   ├── venv/         # Python virtual environment (created during setup)
│   └── requirements.txt
├── package.json      # Root package.json with dev scripts
└── README.md
```

## Prerequisites

- **Node.js** (v18 or higher)
- **Python** (v3.8 or higher)
- **npm** or **yarn**

## Setup Instructions

### 1. Install Node.js Dependencies

From the root directory:

```bash
npm install
```

This will install dependencies for both root and frontend automatically.

### 2. Set Up Python Backend

Navigate to the backend directory and create a virtual environment:

**Windows:**
```bash
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
```

**macOS/Linux:**
```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Verify Backend Setup

Test that the backend works independently:

```bash
cd backend
.\venv\Scripts\activate  # Windows
# or
source venv/bin/activate  # macOS/Linux

python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Visit `http://127.0.0.1:8000/health` in your browser. You should see `{"status":"ok"}`.

### 4. Run Development Mode

From the root directory:

```bash
npm run dev
```

This will:
1. Start the Next.js dev server on `http://localhost:3000`
2. Wait for the frontend to be ready
3. Launch Electron, which will:
   - Spawn the FastAPI backend process
   - Wait for the backend to be available
   - Load the Next.js frontend in an Electron window

## Development Scripts

- `npm run dev` - Start frontend and Electron in development mode
- `npm run dev:frontend` - Start only Next.js dev server
- `npm run dev:electron` - Start only Electron (waits for frontend)
- `npm run build` - Build frontend and prepare for production
- `npm run build:frontend` - Build Next.js app only
- `npm run install:all` - Install all Node.js dependencies

## API Endpoints

The backend provides the following endpoints:

- `GET /health` - Health check endpoint
  - Returns: `{"status": "ok"}`

- `GET /api/hello` - Hello endpoint
  - Returns: `{"message": "Hello from FastAPI"}`

## Production Build

### Building the Frontend

```bash
npm run build:frontend
```

This creates a production build in `frontend/.next/`.

### Packaging Electron App

For production, you'll need to:

1. **Build Next.js for static export** (modify `next.config.js`):
   ```js
   const nextConfig = {
     output: 'export', // Static export
     distDir: 'out',
   }
   ```

2. **Package Python Backend** using PyInstaller:
   ```bash
   cd backend
   .\venv\Scripts\activate
   pip install pyinstaller
   pyinstaller --onefile --name backend backend/main.py
   ```

3. **Update Electron main.js** for production:
   - Point to the static Next.js build instead of `localhost:3000`
   - Update Python executable path to the bundled PyInstaller executable
   - Remove DevTools opening code

4. **Package Electron** using electron-builder or electron-packager:
   ```bash
   npm install --save-dev electron-builder
   ```
   
   Add to `package.json`:
   ```json
   {
     "build": {
       "appId": "com.yourcompany.desktop-app",
       "files": [
         "electron/**/*",
         "frontend/out/**/*",
         "backend/dist/**/*"
       ],
       "win": {
         "target": "nsis"
       }
     }
   }
   ```

   Then build:
   ```bash
   npx electron-builder
   ```

### Production Considerations

1. **Static Next.js Build**: 
   - Change `next.config.js` to use `output: 'export'` for static files
   - Update Electron to load from `file://` protocol pointing to the `out` directory

2. **Python Backend Bundling**:
   - Use PyInstaller to create a standalone executable
   - Update `electron/main.js` to point to the bundled executable
   - Include the executable in the Electron app package

3. **Electron Configuration**:
   - Remove DevTools in production
   - Update `loadURL`/`loadFile` to point to static files
   - Ensure backend executable path is correct for packaged app

## Security Features

- **Context Isolation**: Enabled (`contextIsolation: true`)
- **Node Integration**: Disabled (`nodeIntegration: false`)
- **Preload Script**: Used for secure API exposure
- **CORS**: Configured in FastAPI backend

## Troubleshooting

### Backend won't start

- Ensure Python virtual environment is created and activated
- Verify all dependencies are installed: `pip install -r requirements.txt`
- Check that port 8000 is not already in use

### Frontend won't connect to backend

- Verify backend is running on `http://127.0.0.1:8000`
- Check CORS configuration in `backend/backend/main.py`
- Ensure firewall isn't blocking localhost connections

### Electron window is blank

- Check that Next.js dev server is running on port 3000
- Open DevTools (Ctrl+Shift+I / Cmd+Option+I) to see console errors
- Verify `wait-on` successfully detected the frontend server

## License

MIT
