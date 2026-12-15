# lbgca API (server/app)

The Flask API of lbgca, served by gunicorn in the image `ghcr.io/pazka/lbgca` (api-lbgca.hosh.it).
Python version: the `FROM` line of `server/Dockerfile`; packages: `requirements.txt` (exact pins).

| file | what |
|---|---|
| `main.py` | the Flask app and its routes |
| `wsgi.py` | the entry point gunicorn loads (`app.wsgi:app`) |
| `gunicorn.conf.py` | gunicorn settings (`PORT`, JSON logs, no access log) |
| `config.py` / `config_prod.py` | settings; the image copies `config_prod.py` over `config.py` |
| `models.py`, `services.py`, `utils.py` | database models (SQLite through Flask-SQLAlchemy) and the order / account logic |
| `jsonlog.py` | the JSON log lines (hosh-management AGENTS.md section 11) |
| `smoke.py` | the capability smoke run after each deploy (`POST_DEPLOY`) |

## Run, build, test

Everything runs in containers, never on the host: build the image, run the tests and the container smokes
exactly as `TESTING.md` says ("Run it"). The image starts `gunicorn --conf app/gunicorn.conf.py app.wsgi:app`.
How it is deployed (legacy compose and hosh-deploy): `DEPLOY.md`.
