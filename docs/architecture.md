# BoardMind AI — Architecture

This diagram documents the current application flow based on the Flask routes and helper functions in `app.py`.

```mermaid
flowchart TD
    U[User in browser] --> F[Flask web application]
    F --> P[HTML templates and static assets]
    F --> B[Boardroom debate route]
    B --> CEO[CEO perspective]
    B --> CFO[CFO perspective]
    B --> S[Sales perspective]
    B --> HR[HR perspective]
    CEO --> O[Ollama local inference API]
    CFO --> O
    S --> O
    HR --> O
    O --> R[Role-specific responses]
    R --> D[Final synthesis prompt]
    D --> O
    O --> A[Consolidated recommendation]
    F --> M[Sales prediction route]
    M --> ML[Saved sales model and preprocessor]
    ML --> PR[Predicted sales result]
    A --> F
    PR --> F
    F --> U
```

## Components

- **Browser:** sends requests to the Flask application and renders returned pages.
- **Flask:** serves dashboard and agent pages, handles the boardroom debate, and exposes the sales-prediction endpoint.
- **Executive perspectives:** CEO, CFO, Sales, and HR prompts are sent separately to the configured Ollama model.
- **Ollama:** local inference service configured for `llama3.2:3b`.
- **Sales prediction:** loads the saved model and preprocessor from the `models/` directory when available.

## Runtime notes

- The current Ollama endpoint is configured as `http://localhost:11434/api/generate`; the Ollama service must be reachable from the Flask runtime.
- Sales prediction requires the saved model artifacts in `models/`.
- Set `FLASK_SECRET_KEY` in the environment before deploying. The fallback in the source is for local development only and must be replaced for a public deployment.
