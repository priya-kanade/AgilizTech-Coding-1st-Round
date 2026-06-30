# Hello World API

This project contains a simple Flask API that returns a JSON message.

## Requirements

- Python 3.10+
- Flask

## How to run

### Option 1: From a ZIP file

1. Extract the ZIP file to a folder.
2. Open a terminal in that folder.
3. Create and activate a virtual environment (optional but recommended):

   On Windows:
   ```bash
   py -m venv .venv
   .\.venv\Scripts\activate
   ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

5. Run the app:
   ```bash
   python app.py
   ```

6. Open your browser and visit:
   ```text
   http://127.0.0.1:5000/
   ```

   You should see:
   ```json
   {"message":"Hello World"}
   ```

### Option 2: From GitHub

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd <repo-folder>
   ```

2. Create and activate a virtual environment:
   ```bash
   py -m venv .venv
   .\.venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the app:
   ```bash
   python app.py
   ```

## Files

- app.py - Flask API entry point
- requirements.txt - Python dependencies
