# Planhattan

**Planhattan** is a responsive web application designed to help users
plan their day in New York City by recommending attractions,
restaurants, parks, and museums based on predicted crowd levels and user
preferences.

-   **Live Application**: https://zeli8888.ddns.net/planhattan\
------------------------------------------------------------------------

## Table of Contents

-   Overview\
-   Features\
-   Architecture\
-   Project Structure\
-   Getting Started
    -   Prerequisites\
    -   Configuration\
    -   Installation\
-   Usage\
-   Testing\
-   Deployment\


------------------------------------------------------------------------

## Overview

Planhattan integrates machine learning, geolocation services, and user
preferences to generate optimized daily travel plans. It predicts crowd
density across different points of interest (POIs) in New York City and
recommends locations accordingly.

------------------------------------------------------------------------

## Features

### Recommendation System

-   Predicts busyness levels of POIs using machine learning models\
-   Supports multiple POI categories (attractions, restaurants, parks,
    museums)\
-   Provides top-k recommendations during itinerary planning\
-   Generates full-day travel plans based on user preferences\
-   Considers both distance and crowd levels for optimal suggestions

### User Management

-   Secure user authentication system\
-   Supports:
    -   Traditional login (bcrypt password encryption)\
    -   Google OAuth 2.0 login\
-   Maintains user session state\
-   Stores historical travel plans

### Frontend Application

-   Built with a modern React-based architecture\
-   Interactive planner interface\
-   Map-based visualization using Mapbox\
-   Integration with Google Places API\
-   Modular component structure for scalability

### Security

-   CORS policy restricting frontend-backend communication\
-   Spring Boot Security for protected endpoints\
-   CSRF protection for sensitive operations

------------------------------------------------------------------------

## Architecture

The system consists of three main components:

1.  Frontend -- React-based user interface\
2.  Backend API -- Spring Boot REST API\
3.  Machine Learning Service -- Predicts crowd levels

------------------------------------------------------------------------

## Project Structure

### Frontend

    src/
    ├── api/
    ├── assets/
    ├── components/
    ├── contexts/
    ├── pages/
    │   ├── home/
    │   ├── login-signup/
    │   └── planner/
    │       ├── Categories/
    │       ├── CategoryComponents/
    │       ├── discover/
    │       ├── myplans/
    │       ├── recommendation/
    │       └── PlannerLayout

### Backend

-   `src/` -- Spring MVC structure (controllers, services, models)\
-   `docs/` -- API examples and documentation\
-   `uploads/` -- user-uploaded files\
-   `JMeter/` -- load testing results\
-   `Jacoco/` -- test coverage reports\
-   Deployment files:
    -   `mysql.yaml`
    -   `planhattan-api.yaml`
    -   `Jenkinsfile`

------------------------------------------------------------------------

## Getting Started

### Prerequisites

-   Node.js / npm or yarn\
-   Java (Spring Boot)\
-   Maven\
-   Docker (optional)\
-   MySQL

------------------------------------------------------------------------

### Configuration

#### Backend Environment Variables

    PLANHATTAN_MYSQL_URL=your_mysql_database_url
    DB_PASSWORD=your_mysql_password
    PLANHATTAN_MYSQL_VOLUME=your_mysql_volume
    PLANHATTAN_ML_URL=your_ml_service_url
    PLANHATTAN_UPLOADS=your_uploads_path
    GOOGLE_OAUTH2_CLIENT_ID=your_google_client_id
    GOOGLE_OAUTH2_CLIENT_SECRET=your_google_client_secret
    OPEN_WEATHER_KEY=your_openweather_key

#### Frontend Environment Variables

    VITE_PLANHATTAN_API_BASE_URL=https://zeli8888.ddns.net/planhattan/api
    VITE_REACT_APP_CONTEXT=/planhattan
    VITE_MAPBOX_TOKEN=your_mapbox_token
    VITE_GOOGLE_PLACES_API_KEY=your_google_places_key

------------------------------------------------------------------------

### Installation

#### Frontend Setup

    cd PlanHattan-front-end
    npm install
    npm run dev

#### Backend Setup

    cd PlanHattan-back-end
    mvn test

Optional:

    mvn test jacoco:report

------------------------------------------------------------------------

## Usage

### Running with Docker

    docker pull zeli8888/planhattan-api:{version}
    docker compose -p planhattan -f mysql.yaml up -d
    export version={version}
    docker compose -p planhattan -f planhattan-api.yaml up -d

Access:

    http://127.0.0.1:8000

------------------------------------------------------------------------

## Testing

-   Unit tests for controllers and services\
-   Integration tests for authentication and security\
-   100% test coverage via Jacoco\
-   Load testing with JMeter

------------------------------------------------------------------------

## Deployment

-   Jenkins pipeline via `Jenkinsfile`\
-   Docker-based deployment\
-   Nginx recommended for HTTPS

------------------------------------------------------------------------


