# Installation and Setup

## Prerequisites

Install and verify:

- Python 3
- Git
- Docker Engine
- Docker Compose plugin

Check versions:

```bash
python3 --version
git --version
docker --version
docker compose version
```

The exact minimum versions should be recorded after the project environment is chosen.

## Clone the Repository

Replace the placeholder URL with the repository URL:

```bash
git clone <YOUR_REPOSITORY_URL>
cd chaos-kitchen
```

## Create a Virtual Environment

On Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies after `requirements.txt` has been created:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run Locally

The local FastAPI development command will typically look like this once `app/main.py` exists:

```bash
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/health` to check the health endpoint and `http://127.0.0.1:8000/docs` to explore the API documentation.

## Run with Docker Compose

After `Dockerfile` and `compose.yaml` have been implemented:

```bash
docker compose up --build
```

Stop the environment with:

```bash
docker compose down
```

To remove the Compose-managed database volume as well, use the destructive command below only if you are sure the test data can be deleted:

```bash
docker compose down --volumes
```

## Configuration

Use environment variables for database host, port, database name, username, and password. Do not commit `.env` files containing secrets. Commit a `.env.example` containing placeholder values instead.

## Troubleshooting

- **Port already in use:** stop the process using the port or configure a different local port.
- **API cannot connect to PostgreSQL:** confirm the database container is healthy and use the Compose service name as the hostname from inside the application container.
- **Dependencies fail to install:** check the active virtual environment and Python version.
- **Docker permission errors:** verify Docker is running and follow the operating system's Docker setup instructions.

These commands describe the intended workflow; adjust them if the implemented file names or configuration differ.