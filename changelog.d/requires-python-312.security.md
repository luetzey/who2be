- Mindestversion für Python von 3.11 auf 3.12 gehoben (`requires-python` in
  allen fünf `pyproject.toml`, mypy `python_version` entsprechend; ruff
  `target-version` bleibt vorerst `py311`, siehe Kommentar dort). Damit
  entfällt im `uv.lock` der soupsieve-2.10-Zweig für Python < 3.11.5 samt
  seiner offenen Dependabot-Alerts; aufgelöst wird nur noch soupsieve 4.1.3.
  Die Images laufen unverändert auf `python:3.14-slim`; wer lokal noch 3.11
  nutzt, braucht ein neueres Python (uv lädt es bei `uv sync` bei Bedarf nach).
