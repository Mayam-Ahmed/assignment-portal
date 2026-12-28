# Assignment Submission Portal

Flask web app where students submit assignment links, with automated tests and CI that reports results to a local receiver.

## Run the application
    pip install -r requirements.txt
    python app.py
Open http://127.0.0.1:5000

## Run the tests
    python -m pytest -v

## Start the local report receiver
    python receiver/receiver.py
The receiver listens on http://127.0.0.1:5001/report and saves each report to `receiver/test-report.json`.

## CI pipeline
GitHub Actions (`.github/workflows/ci.yml`) runs on every push using a self-hosted runner on my computer.
It installs dependencies, runs pytest, builds a JSON report and POSTs it to the receiver
(also when tests fail). Bonus: deploys `demo/` to GitHub Pages on `main` only if tests pass, and emails the report.

## Self-hosted runner
GitHub repo -> Settings -> Actions -> Runners -> New self-hosted runner (Windows), then run `run.cmd`.
Demo run 1: passing pipeline


## Lab Final: Dockerfile Method

```
docker build -t assignment-portal .
docker run -d --name portal -p 5000:5000 -v portal-data:/data assignment-portal
docker run --rm assignment-portal python -m pytest -v
docker rm -f portal
```

## Lab Final: Docker Compose Method

```
docker compose up -d --build
docker compose run --rm test
docker compose down
```

`docker compose down` keeps the saved submissions. `docker compose down -v` also deletes the named volume.

Bonus: images are pushed to Docker Hub and the deployment is health checked.

 new demo.
