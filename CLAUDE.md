# CLAUDE.md
_Guidance for Claude Code (claude.ai/code) when working in this repository. If it's also useful to humans (probably most things!), put the instructions in README.md instead._

Import @README.md

## Quick Reference

### Essential Commands
```bash
make dev-compose    # Start local dev environment (localhost:8080)
make check          # Run lint, unit tests, and integration tests
make publisher      # Build the CLI tool (outputs to ./bin/mcp-publisher)
make help           # Show all available make targets
```

Always prefer `make` targets over custom commands.

### Project Structure
- `cmd/` - Application entry points (publisher CLI)
- `internal/` - Private application code (api, auth, config, database, service, validators)
- `pkg/` - Public packages (API types in `pkg/api/v0/`, data models in `pkg/model/`)
- `tests/` - Integration tests
- `docs/` - Documentation

### Code Conventions
- Go 1.24.x with golangci-lint v2.4.0
- API types live in `pkg/api/v0/`
- Data models for server.json in `pkg/model/`
- Database layer uses PostgreSQL
- Container images built with ko

### Testing
Run `make check` before committing. This runs:
- Linting (golangci-lint)
- Unit tests
- Integration tests

### Authentication Methods
The registry supports multiple auth methods for publishing:
- GitHub OAuth / GitHub OIDC
- DNS verification
- HTTP verification

Namespace ownership is validated when publishing (e.g., `io.github.username/server-name`).
