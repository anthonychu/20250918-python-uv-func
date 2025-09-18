# Python Azure Functions with uv example

## Prerequisites

- uv

## Running locally

### uv run

1. Run `uv run func start`
    This will create the virtual environment, install dependencies, and start the function app.

### Activating the virtual environment manually

1. Run `uv sync` to create the virtual environment and install dependencies.
1. Activate the virtual environment:
    - On Windows: `.\.venv\Scripts\activate`
    - On macOS/Linux: `source .venv/bin/activate`
1. Run `func start` to start the function app.

## Deploying to Azure

As of 2025-09-18, Azure Functions does not natively support uv projects because they don't contain a requirements.txt file in the root directory. To deploy the project, you'll need to ensure that a requirements.txt file is created and contains the up-to-date dependencies.

1. Run `uv export --format requirements-txt > requirements.txt` to create a requirements.txt file with the current dependencies.
1. Use the Azure Functions Core Tools to deploy the function app:
   ```bash
   func azure functionapp publish <YourFunctionAppName>
   ```

Ensure that you run the `uv export` command each time you update your dependencies to keep the requirements.txt file current.

