# AutoQA Studio

AutoQA Studio is an automated web testing recorder and replay tool. It allows you to visually map and record interactions with web applications and replay them later to automatically verify UI functionality and generate PDF test reports.

## Features

- **Web Recording**: Record clicks and interactions intelligently using Playwright. Elements and xpaths are automatically mapped.
- **Replay & Test Validation**: Automatically re-execute the recorded workflows step-by-step to test for regression.
- **Visual PDF Reporting**: Generates a detailed PDF report upon completion, embedding step-by-step screenshots and highlighting pass/fail execution statuses.
- **Local Application**: Entirely self-contained using Python and Flask, ensuring your test cases and reports stay on your local machine.

## Prerequisites

- **Python 3.10+**
- **pip**

## Installation

1. **Activate the Virtual Environment (Recommended)**
   If you have the `.venv` correctly set up, ensure it is activated:
   ```bash
   # On Windows
   .\.venv\Scripts\activate
   
   # On macOS/Linux
   source .venv/bin/activate
   ```

2. **Install Python Dependencies**
   Install the required libraries such as Flask, Playwright, fpdf2, and Pillow:
   ```bash
   pip install -r requirements.txt
   ```

3. **Install Playwright Browsers**
   This project specifically uses the Chromium browser engine for recording and replaying:
   ```bash
   playwright install chromium
   ```

## Usage

1. **Start the Application**
   Run the Flask server:
   ```bash
   python app.py
   ```

2. **Open the Studio**
   Open your browser and navigate to:
   ```text
   http://127.0.0.1:8000
   ```

3. **Record a Test**
   - Provide a **Test Case Name** and the **Target URL**.
   - Click "Start Recording". A Chromium instance will pop up where you can interact with the page.
   - Click "Stop & Save" on the studio interface when you're finished.

4. **Replay & Reporting**
   - From the Test Suite table, click the "Replay" action next to any saved test.
   - The tool will automatically navigate and replicate the actions, saving step screenshots along the way.
   - Upon completion, you can download the generated **PDF Report** displaying the test results.

## Project Structure

- `app.py`: Main Flask application, routes, and thread management.
- `recorder.py`: `WebRecorder` core, responsible for injecting action-listeners into the page and converting DOM clicks into storable `.json` tests.
- `replayer.py`: `WebReplayer` core, responsible for reading a `.json` test file and driving headless interactions.
- `pdf_report.py`: Utility to parse the replay results and stitch screenshots into a visually digestible `fpdf2` document.
- `recordings/`: Holds the saved JSON test files automatically.
- `reports/`: Stores the final generated PDF artifacts.
- `screenshots/`: Holds visual verification steps for tests.
