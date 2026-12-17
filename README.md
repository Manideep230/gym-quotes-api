# Gym Quotes API

A small FastAPI service that returns one randomly selected fitness quote from SQLite. The repository includes a populated database, so you can try the API immediately.

## Run locally

```sh
python -m pip install -r requirements.txt
python main.py
```

Open [the interactive API docs](http://localhost:10000/docs) or request a quote directly.

```sh
curl http://localhost:10000/quote
```

| Request | Response |
| --- | --- |
| `GET /` | A JSON message indicating the service is running |
| `GET /quote` | A JSON object with `quote` and `author` fields |

An empty table returns HTTP 404. A database error returns HTTP 500. If a request fails, check that you started the server from the repository root so SQLite can find `quotes.db`.

## Data and deployment

[main.py](main.py) defines both routes. [init_db.py](init_db.py) loads the [source quotes](quotes.json) into SQLite. Review the initialization script before reloading an existing database. [render.yaml](render.yaml) contains the Render service configuration.
