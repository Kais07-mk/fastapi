# Hello World FastAPI

A simple Hello World REST API built using FastAPI and Uvicorn.

## Features

- GET / endpoint
- Returns JSON response
- Auto-generated API documentation

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/hello-api.git
cd hello-api
```

Create virtual environment:

```bash
python -m venv venv
```

Activate environment:

Windows:
```bash
venv\Scripts\activate
```

Mac/Linux:
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Application

```bash
uvicorn main:app --reload
```

Visit:

http://127.0.0.1:8000/

## API Endpoint

GET /

Response:

```json
{
  "message": "hello world"
}
```

## API Docs

Swagger UI:
http://127.0.0.1:8000/docs
