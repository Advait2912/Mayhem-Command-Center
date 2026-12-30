# Contributing to Mayhem

Mayhem explores traffic-event forecasting and model retraining. Small, reproducible improvements to documentation, data validation, model evaluation and dashboard usability are welcome.

## Set up

Fork and clone the repository, make a branch, and follow the [manual local setup](README.md#quick-start-local-development). Use Python 3.12+ and Node.js. Keep Supabase and other service credentials private; the default local CSV mode is preferred for development. Do not point tests at shared or production storage.

Run the backend and frontend using the documented local launch scripts. For an existing environment, avoid the destructive fresh-setup scripts.

## Validate a change

- For a backend change, reproduce the original problem and compare expected and actual API responses with local data.
- For ML changes, document the dataset split, metric, baseline and model version; avoid claims based on a single favorable example.
- For dashboard changes, test the relevant interaction and empty, loading and error states.
- Do not use real personal or sensitive traffic data in public fixtures, logs or pull requests.

## Pull request

Open a focused pull request against the default branch with the context, code changes, validation steps and any limitations. Include screenshots for meaningful UI changes. Ask before adding new paid services, dependencies or production integrations. No license file is currently present; obtain owner permission for redistribution.
