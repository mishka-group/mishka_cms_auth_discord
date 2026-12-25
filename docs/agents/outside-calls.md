# Keys and what goes outside

Read this before you touch a secret, or what Discord is asked.

This package calls nothing itself. It names `Assent.Strategy.Discord`, at Assent's own Discord addresses (API v10), with the `identify` and `email` scopes; the core runs the sign-in through it. There is no webhook.
The keys are those of the Discord application a site's owner makes in [discord.com/developers/applications](https://discord.com/developers/applications), on its OAuth2 page. Its redirect address is the site's
`SignInProvider.callback_url/1`: the site's address followed by `/api/auth/user/provider/callback`.

The plugin names no `base_url` of its own: Assent's addresses are used, and a test holds it.

## What must stay true

1. **The client secret goes one way**: into the form and into the row, sealed. It is never shown again, logged or put in a
   job, an event or an error.
2. **A key is handed only for its own name**: `secret/2` answers `:client_id` and `:client_secret`, and `:error` for anything
   else.
3. **An email the provider did not verify signs nobody in.** An account with no email, or with one Discord has not verified, does not sign in.
4. **No token of Discord is kept.** The core keeps the provider and its user id alone.

## Secrets and AI

Hard rules 11 and 29 in full.

- **No secrets** in files, issues, commits or chat. The client secret is a core `:secret` setting of the site, handed only to
  the client that uses it. What a failure may say of a person: [errors.md](../principles/errors.md).
- **AI only through Mishka Automation**: this package asks for no draft and never names a model. A feature that needed one
  would ask Automation, an optional dependency.
