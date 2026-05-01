# Configuration

ProxBot uses a local configuration file to keep private data and environment-specific values outside the source code.

## Main configuration file

The main file should be:

```bash
config.json
```

This file should not be uploaded to GitHub.

## Example configuration

The repository should include:

```bash
config.example.json
```

This file shows the expected structure without real tokens, passwords, private IPs or sensitive data.

## What should go in config.json?

- Discord bot token
- Allowed Discord server ID
- Allowed user IDs or role IDs
- Proxmox host information
- Internal service URLs
- Ports
- Feature flags
- Logging options

## Security rule

Never commit real secrets.

Do not upload:

- Discord tokens
- API keys
- Passwords
- Private domains
- Internal IPs if you do not want them public
- Webhook URLs

## Recommended files

Your local project should normally have:

```bash
config.json
.env
```

Your public repository should normally have:

```bash
config.example.json
.gitignore
```

## Important

`config.example.json` should explain the structure of the configuration, but it should never contain real private values.