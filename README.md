Demo product site (Flask)

This small demo serves product list and product detail pages without checkout or payment.

Quick start (macOS / zsh):

1. Create and activate a virtual environment (recommended):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
python -m pip install -U pip
python -m pip install -r requirements.txt
```

3. Run the site:

```bash
python main.py
```

4. Open http://127.0.0.1:8000/products

Files added:
- `data/products.json` — sample product data
- `templates/*.html` — Jinja2 templates for list and detail pages
- `static/css/styles.css` — minimal styling

Notes:
- This is for demonstration only and does not process payments or cart flows.

Docker
------

Bring the app up with docker-compose (builds the image and mounts the project):

```bash
docker-compose up --build
```

Stop and remove containers:

```bash
docker-compose down
```

The service listens on port 8000 by default. Use `web-prod` in `docker-compose.yml` to run a non-mounted production variant on port 8001.
