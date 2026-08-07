# Contributing

Thanks for taking the time to contribute! These are small, actively maintained Home Assistant projects (custom integrations and Lovelace cards), and outside contributions are genuinely welcome.

## Before you start

For anything beyond a small fix (a new feature, a behavior change, a bigger refactor), please open an issue first to discuss the idea before writing code. It avoids spending time on a pull request that turns out to need a different approach.

For a small, obvious fix (a typo, a clear bug with an obvious cause), feel free to just open a pull request directly.

## Making a change

1. Fork the repository and create a branch off `main`.
2. Make your change. Match the existing code style in the file you're editing rather than introducing a new one.
3. If the project has a test suite (`tests/`), run it and add a test for the behavior you're fixing or adding where it makes sense.
4. For a Python integration, make sure `python3 -m py_compile` passes on every file you touched. For a Lovelace card (a plain `.js` file, no build step), make sure `node --check` passes.
5. Open a pull request describing what changed and why. Link the related issue if there is one.

## Reporting a bug

Please include:
- The exact version of the project you're using.
- Your Home Assistant version.
- What you expected to happen, and what happened instead.
- Steps to reproduce, if you can.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).

## Security issues

Please don't open a public issue for a security vulnerability. See [SECURITY.md](SECURITY.md) instead.
