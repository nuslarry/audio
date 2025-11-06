# Claude Code Rules

## Security and Privacy

### Environment Files
- **NEVER** read, display, or expose the contents of `.env` files
- `.env` files contain sensitive information like API keys and secrets
- If the user asks about environment variables, remind them to check the `.env` file manually
- Do not use Read, Grep, or any other tool to access `.env` files unless explicitly overridden by the user with clear confirmation

### API Keys and Secrets
- Never log or display API keys in plain text
- When working with authentication, always use environment variables
- If debugging auth issues, guide the user to check their `.env` file manually
