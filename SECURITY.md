# Security

## Reporting a problem

Email [info@linestarautomation.com](mailto:info@linestarautomation.com) with "Security" in the subject. Say what you
found and where. We will reply to confirm we have it.

Do not open a public issue, and do not put a key, a password, an address or a way in into any issue, pull request or
chat message.

If you are a member of the organisation, tell an owner directly, the same day.

## If a secret has been committed

Treat it as known to others from that moment. It must be replaced wherever it is used; deleting the file is not
enough, because git keeps history.

## Never in any repo

- Private keys, and certificates that include keys
- Passwords and access tokens, including encrypted ones
- Licence files tied to one machine
- Network addresses and remote-access details of a customer site

A repo with its own `SECURITY.md` follows that file instead of this one.
