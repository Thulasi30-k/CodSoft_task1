### Dockerized Web Application
This project containerizes a static web page using Nginx and Docker, and runs it on Amazon Linux.
### Tools Used
- Docker
- Nginx
- Amazon Linux 
- Git & GitHub
## Files in this project
index.html - Static web page served by Nginx
Dockerfile - Instructions to build the Docker image
app.py - Flask web application (backend)
requirements.txt - Python dependencies 
index.html - Web page template served by Flask
style.css - Stylesheet for the web page
script.js - Client-side JavaScript
Dockerfile - Instructions to build the Docker image 
## What the code does
1. Uses the official `nginx` base image.
2. Copies `index.html` into the Nginx web root (`/usr/share/nginx/html/`).
3. Serves the page on port `80` inside the container.
4. Maps host port `8080` to container port `80`.
