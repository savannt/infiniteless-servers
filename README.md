# Infiniteless Server Registry

Public server list for the Infiniteless brick building game.

## How It Works

1. **Server Registration**: Servers automatically register by sending their info via GitHub API
2. **Auto-Approval**: Valid entries are committed directly (no manual approval needed)
3. **Heartbeat**: Servers must update their entry every 24 hours or get removed
4. **Client Discovery**: Game clients fetch `servers/*.json` to display available servers

## Server Entry Format

```json
{
  "serverId": "unique-server-id-generated-by-server",
  "serverName": "My Cool LEGO Server",
  "publicKey": "base64-encoded-RSA-public-key",
  "signature": "base64-signature-of-entry-data",
  "ip": "203.0.113.45",
  "port": 7777,
  "maxPlayers": 16,
  "currentPlayers": 3,
  "hostedMods": [
    {
      "id": "custom-bricks",
      "name": "Custom Brick Pack",
      "version": "1.0.0",
      "checksum": "sha256:abc123...",
      "fileSize": 1024000
    }
  ],
  "borrowedMods": [
    {
      "sourceServerId": "other-server-id",
      "modId": "shared-mod",
      "version": "2.0.0"
    }
  ],
  "motd": "Welcome to my server!",
  "description": "A friendly creative building server",
  "gameSettings": {
    "allowFlying": true,
    "allowPvP": false,
    "worldSeed": 12345
  },
  "lastHeartbeat": "2026-02-11T18:30:00Z"
}
```

## For Server Owners

### Automatic Registration (In-Game)

1. Start your server
2. Run command: `/registerserver`
3. Server automatically registers with the master list
4. Heartbeat updates sent every 10 minutes

### Manual Registration

Send POST request to trigger GitHub Action:

```bash
curl -X POST \
  -H "Accept: application/vnd.github.v3+json" \
  -H "Authorization: token YOUR_GITHUB_TOKEN" \
  https://api.github.com/repos/savannt/infiniteless-servers/dispatches \
  -d '{"event_type":"register-server","client_payload":{...server data...}}'
```

## Validation Rules

- **serverId**: Must be unique, generated from server's public key hash
- **publicKey**: RSA public key (2048-bit minimum)
- **signature**: Signs all other fields to prove ownership
- **ip**: Valid IPv4 address
- **port**: 1-65535
- **lastHeartbeat**: ISO 8601 UTC timestamp

## Security

- Each server generates an RSA keypair on first run
- `serverId` is derived from public key (prevents conflicts)
- Updates must be signed with matching private key
- Inactive servers (no heartbeat for 24h) are auto-removed

## API Endpoints

**Fetch Server List:**
```
GET https://raw.githubusercontent.com/savannt/infiniteless-servers/main/servers/
```

**Register/Update Server:**
```
POST https://api.github.com/repos/savannt/infiniteless-servers/dispatches
```

## Mod Hosting

Servers can:
- **Host mods**: Files stored on server, clients download via HTTP
- **Borrow mods**: Reference mods from other servers in the list
- **Share mods**: Other servers can borrow your hosted mods

When clients connect:
1. Fetch server's mod list
2. Download missing mods (from host or borrowed sources)
3. Verify checksums
4. Load and sync

## License

Public domain - anyone can run a server and register it.
