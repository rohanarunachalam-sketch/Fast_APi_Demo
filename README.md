# FastAPI Application

This is a simple FastAPI application created as part of my FastAPI assignment.

## Features

* Created using the FastAPI framework.
* Root endpoint `GET /` returns a welcome message.
* `GET /greet/{name}` accepts a name as a path parameter and returns a personalized greeting.
* Runs using the Uvicorn server.
* Includes automatic interactive API documentation at `/docs`.

## Project Structure

```text
GEN AI_API/
│
├── main.py
└── README.md
```

## Installation

Install FastAPI and Uvicorn using:

```bash
pip install fastapi uvicorn
```

## Run the Application

Run the following command in the terminal:

```bash
uvicorn main:app --reload
```

The application will run at:

```text
http://127.0.0.1:8000
```

## API Endpoints

### 1. Home Endpoint

**GET /**

URL:

```text
http://127.0.0.1:8000/
```

Response:

```json
{
    "message": "Welcome to my FastAPI application!"
}
```

### 2. Greeting Endpoint

**GET /greet/{name}**

This endpoint accepts a name as a path parameter.

Example:

```text
http://127.0.0.1:8000/greet/Rohan
```

Response:

```json
{
    "message": "Hello, Rohan!"
}
```

## Interactive API Documentation

FastAPI automatically provides interactive documentation.

Open:

```text
http://127.0.0.1:8000/docs
```

From the documentation page, the available endpoints can be tested directly in the browser.

## Technologies Used

* Python
* FastAPI
* Uvicorn
