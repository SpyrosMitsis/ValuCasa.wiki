This guide shows you how to deploy the ValuCasa backend using the prebuilt Docker image hosted on Docker Hub.

🔗 Docker Hub: [spyrosmitsis/house-predict](https://hub.docker.com/r/spyrosmitsis/house-predict)

🧱 Prerequisites
Make sure Docker is installed on your system:
📦 Install Docker

🚀 Step 1: Pull and Run the Docker Image
You can deploy the backend instantly with:

```bash
docker run -d -p 8000:8000 spyrosmitsis/house-predict
```
This command will:

Pull the latest image from Docker Hub

Run it in the background `(-d)`

Expose the FastAPI API on your local port `8000`

🔍 Step 2: Test the API
Open your browser and visit:

📍 `http://localhost:8000/docs`

This is the interactive FastAPI Swagger UI, where you can test endpoints like `/predict`.

🛑 Step 3: Stopping the Container
To stop the running container:

List all running containers:

```bach
docker ps
```
Stop the one running ValuCasa:

```bash
docker stop <container_id>
```