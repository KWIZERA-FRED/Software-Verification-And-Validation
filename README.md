# API Verification with GitHub Actions

## Project purpose

This project demonstrates an automated API verification workflow for a small Flask-based User API. Its purpose is to show how automated testing and Continuous Integration (CI) can be used to verify that essential API behaviour remains correct whenever code changes are pushed to GitHub or submitted in a pull request.

The project focuses on validating both successful and unsuccessful API scenarios, producing a test report, and making the results available from the GitHub Actions workflow.

## What was achieved

- Developed a Flask REST API with a health-check endpoint and user-management endpoints.
- Implemented a `GET` endpoint for retrieving an existing user and handling a missing user with a `404 Not Found` response.
- Implemented a `POST` endpoint for creating a user, including validation for the required `name` field.
- Created automated tests with `pytest` and `requests` for health checks, successful user retrieval, missing-user handling, validation failures, and user creation.
- Generated a self-contained HTML test report using `pytest-html`.
- Configured a GitHub Actions CI pipeline to run the verification process automatically on pushes to `main` and `develop`, and on pull requests targeting `main`.
- Uploaded the generated HTML test report as a downloadable GitHub Actions artifact.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Confirms that the API service is available. |
| `GET` | `/api/v1/users/<user_id>` | Retrieves a user by ID. |
| `POST` | `/api/v1/users` | Creates a new user from a JSON request body. |

Example request body for creating a user:

```json
{
  "name": "Bob",
  "role": "Tester"
}
```

The `role` is optional; when it is omitted, the API assigns the default role `User`.

## Running locally

Create and activate a virtual environment, then install the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Start the API in one terminal:

```powershell
python app.py
```

In a second terminal, run the automated tests and generate the report:

```powershell
pytest test_api.py --html=report.html --self-contained-html
```

Open the local report with:

```powershell
Start-Process report.html
```

## Continuous Integration pipeline

The workflow is defined in `.github/workflows/api_verification.yml`. GitHub Actions performs the following steps:

1. Checks out the repository.
2. Sets up Python 3.11.
3. Installs the project dependencies.
4. Starts the Flask API in the background.
5. Executes the API tests and creates `report.html`.
6. Uploads the report as the `api-test-report` artifact, even if a test fails.

This is a CI pipeline. It automatically verifies the application after code changes, but it does not deploy the API, so it is not yet a complete CI/CD deployment pipeline.

## Technologies used

- Python
- Flask
- pytest
- requests
- pytest-html
- Git and GitHub
- GitHub Actions
