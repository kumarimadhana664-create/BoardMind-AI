# BoardMind AI

**An AI-powered business decision support platform with role-based agents and multi-agent discussion.**

BoardMind AI explores how a virtual leadership team can analyse a business question from different perspectives and combine the responses into a single recommendation.

## Live Demo

Not currently listed. The current application uses a locally running Ollama service, so run it in the environment where Ollama is installed.

## Project Overview

The Flask application brings together business-focused AI roles and supporting decision tools. A user can submit a question, receive separate perspectives, and request a consolidated board-style recommendation.

## Features

- **Executive perspectives:** CEO, CFO, Sales, and HR agent prompts.
- **AI boardroom debate:** gathers the role-based responses and asks a final model to produce a recommendation.
- **Individual agent consultation:** send a question to a selected executive role.
- **Sales prediction:** uses a saved machine-learning model and preprocessor when the model files are available.
- **Dashboard and supporting pages:** includes dashboard, digital-twin, analytics, reports, decision, meeting, profile, and settings pages.

## Technology Stack

- **Backend:** Python, Flask
- **AI inference:** Ollama with the configured `llama3.2:3b` model
- **Data and ML utilities:** pandas, joblib
- **HTTP requests:** requests
- **Frontend:** HTML, CSS, JavaScript

## Run Locally

1. Install Python 3.
2. Install the Python packages used by the application:

   ```bash
   pip install Flask pandas joblib requests
   ```

3. Install Ollama and download the configured model:

   ```bash
   ollama pull llama3.2:3b
   ```

4. Start Ollama, then run the Flask application:

   ```bash
   python app.py
   ```

5. Open `http://127.0.0.1:5000` in your browser.

The sales-prediction endpoint also requires the saved model and preprocessor files in the `models/` directory.

## Architecture

See [docs/architecture.md](docs/architecture.md) for the Mermaid architecture diagram and an explanation of the current request flow.

## Configuration and Security

Set a strong, unique `FLASK_SECRET_KEY` environment variable before running the application in a public environment. The fallback value in the source is intended only for local development. Never commit your real secret or API keys. The Ollama inference URL and model are currently configured in `app.py`.

## Project Structure

- `app.py` — Flask routes, agent prompts, Ollama calls, and prediction endpoint
- `templates/` — HTML pages
- `static/` — frontend styles and scripts
- `models/` — saved sales model and preprocessor
- `images/` — image assets

## Developer

**Harini Rajendiran**  
B.Tech Artificial Intelligence & Data Science student  
Sri Manakula Vinayagar Engineering College

Interests: Artificial Intelligence, Machine Learning, AI engineering, and web development.

## Future Improvements

- Require a strong environment-provided Flask secret in production and keep all credentials outside source control.
- Add secure authentication and role-based access control.
- Add automated tests and clearer error handling.
- Document the model dataset, evaluation metrics, and limitations.
- Deploy the AI service with a hosted inference endpoint rather than relying on localhost.

---

*This is an educational project and its generated recommendations should be reviewed by people before being used for real business decisions.*
