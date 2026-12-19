![Screenshot of QuakeWatch](static/experts-logo.svg)

# QuakeWatch

**QuakeWatch** is a Flask-based web application designed to display real-time and historical earthquake data. It visualizes earthquake statistics with interactive graphs and provides detailed information sourced from the USGS Earthquake API. Built using an object‑oriented design and modular structure, QuakeWatch separates templates, utility functions, and route definitions, making it both scalable and maintainable. The application is also containerized with Docker for easy deployment.

## Features

- **Real-Time & Historical Data:** Fetches earthquake data from the USGS API.
- **Interactive Graphs:** Displays earthquake counts over various time periods (e.g., last 30 days, 5-year view) using Matplotlib.
- **Top Earthquake Events:** Shows the top 5 worldwide earthquakes (last 30 days) by magnitude.
- **Recent Earthquake Details:** Highlights the most recent earthquake event.
- **RESTful Endpoints:** Provides endpoints for health checks, status, connectivity tests, and raw data.
- **Clean UI:** Built with Bootstrap 5, featuring a professional navigation bar with a logo.
- **Dockerized:** Easily containerized for streamlined deployment.

## Project Structure

```
QuakeWatch/
├── app.py                  # Application factory and entry point
├── dashboard.py            # Blueprint & route definitions using OOP style
├── utils.py                # Helper functions and custom Jinja2 filters
├── requirements.txt        # Python dependencies
├── static/
│   └── experts-logo.svg    # Logo file used in the UI
└── templates/              # Jinja2 HTML templates
    ├── base.html           # Base template with common layout and navigation
    ├── main_page.html      # Home page content
    └── graph_dashboard.html# Dashboard view with graphs and earthquake details
```

## Installation

### Locally

1. **Pull the Repository:**

   ```bash
  docker pull  noysecops1/quake:v0.1
   ```


## Running the Docker Locally

1. **Compose the Quake Docker:**
Create docker-compose.yaml file


services:
  flask:
    image: quake:v0.0.1
    container_name: my_quake
    ports:
      - "5000:5000"
    restart: always

   ```


2. **Start the composed docker:**

docker compose up

2. **Access the Application:**

   Open your browser and visit [http://127.0.0.1:5000](http://127.0.0.1:5000) to view the dashboard.



## Build

1. Create image from scratch:

creat Dockerfile.yaml

FROM python:3.12-alpine AS builder
WORKDIR /app
COPY /app/requirements.txt /app/
RUN pip install --no-cache-dir --prefix=/install -r /app/requirements.txt

# STAGE 2: Final Image
FROM python:3.12-alpine
WORKDIR /app
COPY --from=builder /install /usr/local
COPY *  /app
CMD ["python", "/app/app.py"]

2. Build using Docker file

docker build -t quake .


