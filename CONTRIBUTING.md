# Contributing to ai-daily

Thank you for your interest in contributing to ai-daily!

## How to Contribute

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Run tests: `python -m pytest tests/`
5. Commit with conventional commits: `git commit -m "feat: add my feature"`
6. Push and open a PR

## Code Style

- Python: follow [PEP 8](https://peps.python.org/pep-0008/)
- Use `ruff` for linting: `ruff check src/`
- Type hints preferred: `mypy src/`

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` — new feature
- `fix:` — bug fix
- `docs:` — documentation changes
- `refactor:` — code refactoring
- `test:` — test additions/changes
- `chore:` — maintenance tasks

## Reporting Issues

Use the GitHub issue tracker. Please include:
- Description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Relevant logs or screenshots
