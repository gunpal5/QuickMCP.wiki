QuickMCP supports various authentication mechanisms to secure your MCP servers. This document details the built-in authenticators and how to implement custom authentication.

## Built-in Authenticators

### API Key Authentication

Adds an API key to the header or query parameter of each request.

```csharp
// In code
var apiKeyAuthenticator = new ApiKeyAuthenticator(
    apiKey: "your-api-key",
    paramName: "X-API-Key",
    location: "header" // or "query"
);
serverInfoBuilder.AddAuthentication(apiKeyAuthenticator);

// In configuration
var config = new BuilderConfig
{
    // Other config...
    Authentication = new AuthConfig
    {
        Type = "apiKey",
        Settings = new Dictionary<string, string>
        {
            { "apiKey", "your-api-key" },
            { "paramName", "X-API-Key" },
            { "location", "header" }
        }
    }
};
```

### Basic Authentication

Adds a Base64 encoded username and password to the `Authorization` header.

```csharp
// In code
var basicAuthenticator = new BasicAuthenticator(
    username: "username",
    password: "password"
);
serverInfoBuilder.AddAuthentication(basicAuthenticator);

// In configuration
var config = new BuilderConfig
{
    // Other config...
    Authentication = new AuthConfig
    {
        Type = "basicAuth",
        Settings = new Dictionary<string, string>
        {
            { "username", "username" },
            { "password", "password" }
        }
    }
};
```

### Bearer Token Authentication

Adds a token to the `Authorization` header with the `Bearer` prefix.

```csharp
// In code
var bearerAuthenticator = new BearerTokenAuthenticator(
    token: "your-token"
);
serverInfoBuilder.AddAuthentication(bearerAuthenticator);

// In configuration
var config = new BuilderConfig
{
    // Other config...
    Authentication = new AuthConfig
    {
        Type = "bearerToken",
        Settings = new Dictionary<string, string>
        {
            { "token", "your-token" }
        }
    }
};
```

### OAuth 2.0 Client Credentials Authentication

Obtains an access token from a token endpoint using client credentials flow.

```csharp
// In code
var oauthAuthenticator = new OAuth2Authenticator(
    tokenUrl: "https://auth.example.com/token",
    clientId: "your-client-id",
    clientSecret: "your-client-secret",
    scope: "read write" // Optional
);
serverInfoBuilder.AddAuthentication(oauthAuthenticator);

// In configuration
var config = new BuilderConfig
{
    // Other config...
    Authentication = new AuthConfig
    {
        Type = "oAuth",
        Settings = new Dictionary<string, string>
        {
            { "tokenUrl", "https://auth.example.com/token" },
            { "clientId", "your-client-id" },
            { "clientSecret", "your-client-secret" },
            { "scope", "read write" } // Optional
        }
    }
};
```

### Custom Header Authentication

Adds a specified header with a value to each request.

```csharp
// In code
var customHeaderAuthenticator = new CustomHeaderAuthenticator(
    headerName: "X-Custom-Auth",
    headerValue: "custom-value"
);
serverInfoBuilder.AddAuthentication(customHeaderAuthenticator);

// In configuration
var config = new BuilderConfig
{
    // Other config...
    Authentication = new AuthConfig
    {
        Type = "customHeader",
        Settings = new Dictionary<string, string>
        {
            { "headerName", "X-Custom-Auth" },
            { "headerValue", "custom-value" }
        }
    }
};
```

## Authentication with the CLI

When using the CLI, you'll be prompted for the necessary authentication parameters:

```bash
quickmcp build config --spec-url https://api.example.com/swagger.json --auth bearer
```

The CLI will prompt you for:
- The bearer token value
- Whether to store the token in the configuration file
- If not storing in config, guidance on setting it as an environment variable

## Environment Variables for Authentication

For security, store sensitive authentication information in environment variables instead of configuration files:

```csharp
// In code
var apiKey = Environment.GetEnvironmentVariable("API_KEY");
var apiKeyAuthenticator = new ApiKeyAuthenticator(apiKey, "X-API-Key", "header");
serverInfoBuilder.AddAuthentication(apiKeyAuthenticator);

// In configuration
var config = new BuilderConfig
{
    // Other config...
    Authentication = new AuthConfig
    {
        Type = "apiKey",
        Settings = new Dictionary<string, string>
        {
            { "apiKey", "$ENV:API_KEY" }, // Reference environment variable
            { "paramName", "X-API-Key" },
            { "location", "header" }
        }
    }
};
```

## Best Practices

1. **Secure Storage**: Never hardcode authentication credentials in source code
2. **Environment Variables**: Use environment variables for sensitive information
3. **Refresh Tokens**: Implement token refresh logic for OAuth authentication
4. **Error Handling**: Add proper error handling for authentication failures
5. **Logging**: Log authentication issues (without exposing sensitive data)
6. **Testing**: Test authentication with mock credentials during development
