# Mutual Aid Mapper

A community-focused web application that connects people offering and seeking mutual aid. Organizations and individuals can report their mutual aid activities, making it easier for community members to find local support and resources through an interactive map interface.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Run the application:
```bash
npm run dev
```

This will start both the backend server (port 5000) and React frontend (port 3000).

### Build and run with Docker

Prerequisite: Ensure you have [installed docker](https://docs.docker.com/engine/install/)

1. Build the docker image with:
```bash
    sudo docker build -t mapper:1.0.0 .
```

2. Run the docker image with:
```bash
    sudo docker run mapper:1.0.0
```

TODO: deploy a release with a docker container

## Usage

- Fill out the form to submit mutual aid activities
- Submit mutual aid activities with location data
- Real-time updates when new activities are submitted

## Features

- Report mutual aid activities with location data
- Interactive map with color-coded markers
- Real-time updates when new activities are reported
- Responsive design for mobile and desktop
