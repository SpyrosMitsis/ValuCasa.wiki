This guide will show you how to deploy ValuCasa using Uvicorn.
This method is great for running the backend in a Python environment without Docker.

🧱 Prerequisites
Before starting, make sure you have the following installed:

Python 3.9+: [Download Python](https://www.python.org/downloads/)

pip: Python’s package installer (should come with Python)

Uvicorn: ASGI server for running FastAPI applications

Git (optional, for cloning the repository)

📋 Step 1: Install Dependencies
Make sure you're in the project directory, then install the necessary Python packages using the requirements.txt:

```bash
pip install -r requirements.txt
```
This will install all the required dependencies, including FastAPI, Uvicorn, and any other libraries used by the project.

🚀 Step 3: Run the FastAPI Application
To start the server, run Uvicorn using the command below. This will launch the FastAPI application on http://localhost:8000:

```bash
uvicorn backend.main:app --reload
```
Explanation:

`backend.main:app` points to the FastAPI app object in main.py located in the backend folder.

`--reload` makes the server restart automatically when code changes are made (useful for development).

🔍 Step 4: Test the API
Visit the interactive documentation provided by FastAPI:

📍 `http://localhost:8000/docs`

From there, you can test the /predict endpoint and other API features.

🛑 Step 5: Stopping the Application
To stop the Uvicorn server, simply press `Ctrl+C` in the terminal where it’s running.