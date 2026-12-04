# Contributing to Guided Intake

Thanks for your interest. Issues, ideas and pull requests are all welcome.

## Ways to help

- **Report a bug.** Open an issue with the bug template. Include your ServiceNow release (for example, Zurich), the API call or screen involved, and any `[Guided Intake]` or `[Guided Intake API]` lines from the System Log.
- **Suggest a feature.** Open an issue with the feature template and describe the intake process you're trying to support. Real use cases shape the roadmap.
- **Share a criterion or profile.** Well-written criteria are the most reusable part of the app. If you've written good ones for a common process, open an issue or PR with them.
- **Pick up a roadmap item.** See [Known gaps and roadmap](docs/manual.md#known-gaps-and-roadmap).

## Development setup

1. Use a personal developer instance (PDI) from the [ServiceNow Developer Program](https://developer.servicenow.com/). Don't develop against a production instance.
2. Fork this repository.
3. In Studio, import the app from your fork (**Import From Source Control**). See [Install](README.md#install).
4. Create a branch in Studio for your change, commit from Studio, and open a pull request against `main`.

## Pull request guidelines

- Keep changes focused: one feature or fix per PR.
- Respect the design: front ends call the API and never write tables directly, and the platform (not the AI) calculates readiness.
- Don't weaken ACLs or the protected fields listed in the [manual](docs/manual.md#protected-fields) without explaining why in the PR.
- Update `docs/manual.md` when behavior, fields or endpoints change, and add a line to `CHANGELOG.md`.
- Never commit instance URLs, credentials, OAuth secrets or real requester data.

## Code of conduct

Be respectful and constructive. Harassment or personal attacks aren't tolerated.
