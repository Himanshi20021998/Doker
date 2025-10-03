# Doker

# Flask App in Docker

A simple Python Flask application containerized with Docker.  
This project is configured to run smoothly in **GitHub Codespaces**, so no local setup is required.

## Features
- Python Flask web server
- Dockerized environment
- Ready-to-run in GitHub Codespaces

## Project Structure
flask-demo/

├── app.py # Flask application

├── requirements.txt # Python dependencies

└── Dockerfile # Docker build instructions

## Usage
Open this repository in **GitHub Codespaces** and start the container with Docker to run the Flask app.

## How to start the application?
Once the Codespace loads, open the terminal (bottom panel or Terminal → New Terminal).

Navigate to your project folder and run in terminal: 
1. cd flask-demo
2. docker build -t flask-demo .    # Rebuild if you made changes (Optional)
3. docker run -d -p 5000:5000 flask-demo
