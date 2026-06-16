# Issue Tracker API

A basic project built to experiment with and learn the fundamentals of 
FastAPI.

## Learning Goals

*   **Learn FastAPI**: Explore the framework, setting up routing, and 
    handling requests.

## Setup Instructions

### 1. Clone the Project
```bash
git clone https://github.com
cd issue-tracker-api
```

### 2. Install Dependencies
This project uses `uv` for fast package management. Run this command to 
install everything:
```bash
uv sync
```

### 3. Run the Project
Start the local development server with `uv`:
```bash
uv run fastapi dev main.py
```

## Testing the API

Once the server is running, you can experiment with the API endpoints 
directly from the interactive browser documentation:

http://localhost:8000/docs

Any changes made through the documentation page will automatically update 
the local JSON data store.