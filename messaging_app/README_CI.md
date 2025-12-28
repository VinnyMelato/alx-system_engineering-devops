CI/CD and local test instructions

Quick steps to run Jenkins locally (Docker):

1. Run Jenkins in Docker:

```bash
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```

2. In Jenkins UI (http://localhost:8080) install recommended plugins and add a Username/Password credential with id `dockerhub` for pushing images.

GitHub Actions:

- `messaging_app/.github/workflows/ci.yml` — runs tests, flake8, and uploads `junit` and `coverage.xml` artifacts.
- `messaging_app/.github/workflows/dep.yml` — builds and pushes Docker image to Docker Hub. Set repository secrets `DOCKER_USERNAME` and `DOCKER_PASSWORD`.

Run tests locally:

```bash
python -m pip install --upgrade pip
pip install -r messaging_app/requirements.txt
cd messaging_app
coverage run -m pytest --junitxml=junit-report.xml
coverage xml -o coverage.xml
```

If tests rely on MySQL, run a local MySQL container:

```bash
docker run -d --name mysql-test -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=messaging_db -p 3306:3306 mysql:5.7
```
