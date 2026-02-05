# Contributing to sentinel-reverse

Thank you for your interest in contributing to sentinel-reverse! This document provides guidelines for contributions.

## Development Setup

```bash
git clone https://github.com/sgInnora/sentinel-reverse.git
cd sentinel-reverse
pip install -e ".[dev,all]"
```

## Running Tests

```bash
pytest tests/ -v
```

## Code Style

We use [Ruff](https://github.com/astral-sh/ruff) for linting:

```bash
ruff check sentinel_reverse/
ruff format sentinel_reverse/
```

## Pull Request Process

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Write tests for your changes
4. Ensure all tests pass
5. Submit a pull request with a clear description

## Reporting Issues

- Use GitHub Issues
- Include Python version, OS, and hardware info
- Provide minimal reproduction steps
- Include error messages and stack traces

## Areas for Contribution

- **New binary format support** — Add parsers for new formats
- **Analysis strategies** — Implement new iteration strategies
- **Model integrations** — Add support for new LLM frameworks
- **Documentation** — Improve guides and API docs
- **Translations** — Help translate to more languages
- **Performance** — Optimize GPU memory usage and throughput

## Code of Conduct

Be respectful, constructive, and inclusive. We're building tools for security research — use them responsibly.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
