# Traitor Uploader

Uploads assets to an uploader account to be loaded in-game.

## Why?

Because Roblox moderation is too aggressive and bans anything with scripts.

## Setup

A `.env` file should be created:

```toml
ROBLOX_API_KEY="Roblox API key with these permissions: asset-permissions:write; asset:read; asset:write; legacy-asset:manage; user.inventory-item:read"
UPLOADER_ACCOUNT_ID="Roblox user ID that should upload assets"
UNIVERSE_ID="Universe ID that assets should be made available to"
WEB_PASSWORD="Password to access the web interface as a full admin"
PORT="Port to host on"
```

The Roblox account should have permission to edit the experience (in a group, this is the "Edit experiences" permission).