---
description: Register, manage credentials, and control access to saved runs.
---

# Accounts

## Accounts

### Accounts

Use **User → Register…** to create an account. Usernames are stored in lowercase and must contain 5–60 characters.

Use **User → Login / Logout** to manage the active session. The status bar shows the signed-in user. **User → My account…** lets you change your username or password, or permanently delete your account.

Saving and browsing runs requires a signed-in user. Run history only shows the current user's runs.

{% hint style="warning" %}
Deleting an account permanently deletes its saved runs and their evolution steps.
{% endhint %}

Passwords use SHA-256 with a per-user salt and a recovered numeric pepper. This scheme is not suitable for production. See [known-limitations.md](known-limitations.md "mention") for the recommended approach.
