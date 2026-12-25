# Settings

Each is per site, on the Security tab, in the "Sign-in methods" table.

| Key | Type | Default | What it changes |
|---|---|---|---|
| `auth.providers.discord.enabled` | boolean (the core's) | `false` | offers Discord on the site |
| `auth.providers.discord.client_id` | string | empty | the client ID of the site's Discord application |
| `auth.providers.discord.client_secret` | secret | empty | its client secret, stored sealed and never shown again |

The Discord application is made in [discord.com/developers/applications](https://discord.com/developers/applications), on its OAuth2 page, with the redirect address `<site address>/api/auth/user/provider/callback`.
