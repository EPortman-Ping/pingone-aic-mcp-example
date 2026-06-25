# PingOne AIC MCP Server — Example

A minimal MCP server using [mcp-go](https://github.com/mark3labs/mcp-go) and **Streamable HTTP** transport, for testing Gemini Enterprise Custom MCP connector integration.

## Tools

| Tool | Description |
|---|---|
| `list_users` | List / filter users in the AIC alpha realm |
| `provision_user` | Create a new user account |
| `deprovision_user` | Delete a user by email |
| `update_user_status` | Enable or disable a user account |

## Transport

Streamable HTTP via `mcp-go`'s `StreamableHTTPServer`. All MCP traffic is served at `/` (root path).

The server also exposes OAuth discovery endpoints:
- `GET /.well-known/oauth-protected-resource` — RFC 9728
- `GET /.well-known/oauth-authorization-server` — RFC 8414

## Running locally

```bash
cp .env.sample .env
# Fill in AIC_BASE_URL, AIC_ADMIN_CLIENT_ID, AIC_ADMIN_CLIENT_SECRET
source .env
go run .
```

The server listens on `MCP_SERVER_PORT` (default `8080`).

## Running with Docker

```bash
docker build -t pingone-aic-mcp .
docker run --env-file .env -p 8080:8080 pingone-aic-mcp
```

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `MCP_SERVER_PORT` | yes | Port to listen on (Cloud Run expects `8080`) |
| `AIC_BASE_URL` | yes | AIC tenant base URL, e.g. `https://openam-tenant.forgeblocks.com` |
| `AIC_ADMIN_CLIENT_ID` | yes | OAuth client ID with `fr:idm:*` scope |
| `AIC_ADMIN_CLIENT_SECRET` | yes | OAuth client secret |
| `AIC_REALM` | no | Realm path (default: `alpha`) |
| `MCP_REQUIRED_SCOPES` | yes | Space-separated scopes advertised in OAuth discovery |

## MCP handshake (Streamable HTTP)

```
POST /   ← initialize
GET  /   ← open SSE stream
POST /   ← initialized (notification)
POST /   ← tools/list
POST /   ← tools/call  (tool invocation)
```
