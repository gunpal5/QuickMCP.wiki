QuickMCP CLI includes a powerful feature to build Claude Desktop extensions (`.mcpb` packages) with AI-powered metadata generation. This tool streamlines the process of creating installable extensions for Claude Desktop from your MCP server configurations.

## Overview

The `build ce` command (also available as `build claude-extension` or `build claude`) creates a complete Claude Desktop extension package that includes:

- **manifest.json** - Extension metadata and configuration
- **MCP server configuration** - Your API server setup with authentication
- **README.md** - Installation and usage instructions
- **.mcpb package** - Ready-to-install extension file

## Key Features

✨ **AI-Powered Metadata Generation** using Google Gemini 2.5 Flash
- Auto-generates user-friendly descriptions for authentication parameters
- Creates extension metadata (display name, description, keywords)
- Provides format hints for credentials (e.g., "sk_...", "https://...")
- Marks sensitive fields appropriately

🔐 **Smart Authentication Parsing**
- Automatically detects environment variable placeholders (`${VAR}` or `{{VAR}}`)
- Generates helpful user configuration forms
- Maps credentials to Claude Desktop's user_config system

📦 **Two Workflows Supported**
1. **From existing config file** - Build extension from a pre-made configuration
2. **From scratch** - Create config and extension in one command

## Installation

```bash
dotnet tool install -g QuickMCP.CLI
```

## Quick Start

### Build from Existing Config File

If you already have a QuickMCP configuration file with environment variables:

```bash
# With AI metadata generation (recommended)
quickmcp build ce -c path/to/your_config.json -m -k YOUR_GEMINI_API_KEY

# Or set environment variable
export GOOGLE_API_KEY=your_key
quickmcp build ce -c path/to/your_config.json -m
```

### Build from Scratch

Create a new config and extension in one step:

```bash
quickmcp build ce \
  --spec-url https://api.example.com/swagger.json \
  --server-name "My API" \
  --auth oAuthGrantType \
  -m \
  --author-name "Your Company"
```

## Command Options

### Required Options

**One of the following:**
- `-c, --config-path <PATH>` - Use existing configuration file
- `-s, --spec-url <URL>` - Create from OpenAPI/Swagger specification
- `-p, --spec-path <PATH>` - Create from local specification file

**Author Information:**
- `--author-name <NAME>` - Required unless using AI metadata (`-m`)

### AI Metadata Options

- `-m, --ai-metadata` - Enable AI-powered metadata generation
- `-k, --ai-api-key <KEY>` - Google Gemini API key (or use `GOOGLE_API_KEY` env var)

### Extension Metadata Options

- `--display-name <NAME>` - User-friendly extension name
- `-v, --version <VERSION>` - Extension version (default: 1.0.0)
- `-d, --description <TEXT>` - Extension description
- `--author-url <URL>` - Author website URL
- `--homepage <URL>` - Extension homepage
- `--documentation <URL>` - Documentation URL
- `--license <LICENSE>` - License type (default: MIT)
- `--keywords <KEYWORDS>` - Comma-separated keywords
- `--icon <DATA_URI>` - SVG icon data URI

### Other Options

- `-o, --output-path <PATH>` - Output directory
- `--skip-readme` - Don't generate README.md

## Configuration File Format

Your configuration file should include environment variable placeholders for authentication:

```json
{
  "type": "openapi",
  "serverName": "My API",
  "apiSpecPath": "spec.json",
  "apiBaseUrl": "https://api.example.com",
  "authentication": {
    "type": "oAuthGrantType",
    "settings": {
      "tokenUrl": "https://api.example.com/token",
      "grantType": "client_credentials",
      "clientId": "{{CLIENT_ID}}",
      "clientSecret": "{{CLIENT_SECRET}}",
      "scope": "api:read api:write"
    }
  }
}
```

**Supported placeholder formats:**
- `{{VARIABLE_NAME}}` - Double curly braces
- `${VARIABLE_NAME}` - Dollar sign with curly braces

## AI Metadata Generation

When you enable AI metadata with `-m`, Gemini analyzes your configuration and generates:

### For Authentication Variables

For each environment variable like `{{API_KEY}}`, it generates:
- **Title**: User-friendly display name
- **Description**: Clear explanation of what it's for
- **Format Hint**: Expected pattern (e.g., "sk_...", "Bearer ...")
- **Required**: Whether it's mandatory
- **Sensitive**: Whether it contains credentials

**Example AI output:**
```json
{
  "variable_name": "API_KEY",
  "title": "API Key",
  "description": "Enter your API key from the developer dashboard. This authenticates all API requests.",
  "required": true,
  "format_hint": "sk_live_...",
  "sensitive": true
}
```

### For Extension Metadata

AI also generates (if not provided):
- **Display Name**: Professional, user-friendly name
- **Description**: Clear 1-2 sentence description
- **Keywords**: Relevant search keywords
- **Author**: Extracted from API if available
- **Homepage**: Derived from API base URL if applicable

## Examples

### Example 1: Minimal with AI

```bash
quickmcp build ce \
  -c my_api_config.json \
  -m \
  -k AIzaSy...
```

Output:
```
✓ Using existing config file: my_api_config.json
✓ Analyzing configuration and generating metadata...
✓ Using AI-generated display name: My API Server
✓ Using AI-generated description: Access My API services through MCP
✓ Using AI-generated keywords: api, rest, integration
✓ Generated comprehensive metadata successfully!
✓ Generating manifest.json...
✓ Generating README.md...
✓ Creating .mcpb package...
✓ Package created: my_api.mcpb
```

### Example 2: Full Manual Configuration

```bash
quickmcp build ce \
  -s https://api.stripe.com/v1/openapi.yaml \
  --server-name "Stripe API" \
  --auth apiKey \
  --display-name "Stripe Integration" \
  --description "Access Stripe payment APIs via MCP" \
  --author-name "Stripe Inc" \
  --author-url "https://stripe.com" \
  --homepage "https://stripe.com/docs/api" \
  --keywords "stripe,payments,api" \
  --license "MIT" \
  -o ./stripe-extension
```

### Example 3: OAuth with Environment Variables

Config file (`github_config.json`):
```json
{
  "type": "openapi",
  "serverName": "GitHub API",
  "apiSpecUrl": "https://raw.githubusercontent.com/github/rest-api-description/main/descriptions/api.github.com/api.github.com.json",
  "apiBaseUrl": "https://api.github.com",
  "authentication": {
    "type": "bearer",
    "settings": {
      "token": "{{GITHUB_TOKEN}}"
    }
  }
}
```

Build command:
```bash
quickmcp build ce \
  -c github_config.json \
  -m \
  --author-name "GitHub" \
  --author-url "https://github.com"
```

AI will analyze `{{GITHUB_TOKEN}}` and generate:
- Title: "GitHub Token"
- Description: "Personal access token with appropriate scopes for API access"
- Format Hint: "ghp_..."
- Sensitive: true

## Generated Files

After running the command, you'll get:

```
output-directory/
├── manifest.json           # Extension metadata
├── your_api_config.json    # MCP server configuration
├── spec.json              # API specification (if downloaded)
├── README.md              # Installation instructions
└── your_api.mcpb          # Installable package (zip)
```

### manifest.json Structure

```json
{
  "manifest_version": "0.3",
  "name": "my_api",
  "display_name": "My API Server",
  "version": "1.0.0",
  "description": "Access My API services through MCP",
  "author": {
    "name": "Your Company",
    "url": "https://yourcompany.com"
  },
  "icon": "data:image/svg+xml,...",
  "license": "MIT",
  "keywords": ["api", "integration", "mcp"],
  "server": {
    "type": "binary",
    "entry_point": "quickmcp",
    "mcp_config": {
      "command": "quickmcp",
      "args": ["serve", "--config-path", "${__dirname}/my_api_config.json"],
      "env": {
        "API_KEY": "${user_config.apikey}"
      }
    }
  },
  "user_config": {
    "apikey": {
      "type": "string",
      "title": "API Key",
      "description": "Enter your API key from the dashboard",
      "required": true
    }
  },
  "compatibility": {
    "platforms": ["darwin", "win32", "linux"]
  }
}
```

## Installing the Extension

### Step 1: Install QuickMCP CLI

Users of your extension need QuickMCP installed:

**Windows:**
```powershell
.\setup.bat
```

**macOS:**
```bash
chmod +x setup-mac-os.sh
./setup-mac-os.sh
```

**Linux:**
```bash
chmod +x setup-linux.sh
./setup-linux.sh
```

Or manually:
```bash
dotnet tool install -g quickmcp.cli
```

### Step 2: Install Claude Desktop

Download from https://claude.ai/download

### Step 3: Install Your Extension

1. Open Claude Desktop
2. Go to **Settings > Extensions**
3. Click **"Install Extension..."**
4. Select your `.mcpb` file
5. Configure the required credentials
6. Restart Claude Desktop

## Best Practices

### 1. Use Environment Variables for Credentials

Always use placeholders for sensitive data:

✅ **Good:**
```json
{
  "authentication": {
    "settings": {
      "apiKey": "{{API_KEY}}"
    }
  }
}
```

❌ **Bad:**
```json
{
  "authentication": {
    "settings": {
      "apiKey": "sk_live_hardcoded_key_123"
    }
  }
}
```

### 2. Enable AI Metadata for Better UX

AI-generated descriptions are much more helpful:

**Without AI:**
- Title: "API_KEY"
- Description: "Enter your API_KEY"

**With AI:**
- Title: "API Key"
- Description: "Personal API key from your account dashboard. Used to authenticate requests. Keep this secret!"
- Format: "sk_..."

### 3. Test Your Extension

Before distributing:

```bash
# Build the extension
quickmcp build ce -c config.json -m

# Test it locally
unzip your_api.mcpb -d test/
quickmcp serve -c test/your_api_config.json
```

### 4. Provide Clear Documentation

The auto-generated README includes installation instructions, but consider:
- Adding API usage examples
- Documenting required scopes/permissions
- Including troubleshooting tips

## Troubleshooting

### "Author name is required"

**Solution:** Either provide `--author-name` or enable AI with `-m`:

```bash
# Option 1: Manual
quickmcp build ce -c config.json --author-name "Your Company"

# Option 2: AI
quickmcp build ce -c config.json -m -k YOUR_API_KEY
```

### "Config file not found"

Check your path is correct and use absolute paths if needed:

```bash
quickmcp build ce -c "D:/Projects/my-api/config.json" -m
```

### "No config file found after build"

The build process creates the config in a subdirectory. Check the output:

```bash
# Specify output path explicitly
quickmcp build ce -s spec.json -o ./output -m
```

### AI Metadata Not Generated

Ensure:
1. You have `-m` flag enabled
2. API key is set: `-k YOUR_KEY` or `export GOOGLE_API_KEY=...`
3. You have internet connection for Gemini API

## Advanced Usage

### Custom Icon

Provide an SVG data URI:

```bash
quickmcp build ce \
  -c config.json \
  --icon "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg'..." \
  -m
```

### Multiple Environments

Create different extensions for dev/prod:

```bash
# Production
quickmcp build ce \
  -c prod_config.json \
  --display-name "My API (Production)" \
  -v 1.0.0 \
  -m

# Development
quickmcp build ce \
  -c dev_config.json \
  --display-name "My API (Development)" \
  -v 1.0.0-dev \
  -m
```

### Batch Processing

Build multiple extensions:

```bash
for config in configs/*.json; do
  quickmcp build ce -c "$config" -m -k $GOOGLE_API_KEY
done
```

## API Reference

### Command Aliases

All of these are equivalent:
- `quickmcp build ce`
- `quickmcp build claude-extension`
- `quickmcp build claude`

### Environment Variables

- `GOOGLE_API_KEY` - Default API key for Gemini (avoids `-k` flag)

### Exit Codes

- `0` - Success
- `1` - Error (config not found, validation failed, etc.)

## Related Documentation

- [CLI Usage](CLI-Usage) - Complete CLI reference
- [Authentication Options](Authentication-Options) - Configure authentication
- [Configuration Methods](Configuration-Methods) - Build configuration files

## Support

For issues or questions:
- GitHub Issues: https://github.com/gunpal5/QuickMCP/issues
- Documentation: https://github.com/gunpal5/QuickMCP/wiki

## License

MIT License - See [LICENSE](https://github.com/gunpal5/QuickMCP/blob/main/LICENSE) for details.
