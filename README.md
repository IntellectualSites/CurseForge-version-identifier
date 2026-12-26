# CurseForge-version-identifier

This repository bundles a cron based GitHub action, which runs every Monday and fetches the latest Minecraft version IDs from CurseForge and publishes them in versions.json.

Version identifiers are used for a variety of API requests, such as the upload API.

## Format

`versions.json` is an array of objects, sorted by `id`:

| Field               | Description                                                       |
|---------------------|-------------------------------------------------------------------|
| `id`                | The version identifier to use in API requests                     |
| `gameVersionTypeID` | The type (group) the version belongs to                           |
| `name`              | The display name, e.g. `1.21.11`                                  |
| `slug`              | The URL-friendly form of the name                                 |
| `apiVersion`        | Returned by CurseForge as is, currently always `null` or empty    |

Names are not unique. `1.1`, for example, exists under several types with a different `id` each, so look up versions by `gameVersionTypeID` and `name` together.
