---
'@modelcontextprotocol/server-legacy': minor
---

Enforce the RFC 6749 §4.1.3 `redirect_uri` binding in the bundled `/token` handler: providers can expose `redirectUriForAuthorizationCode`, and when they do a token request whose `redirect_uri` is missing or differs from the one recorded at authorize time is rejected with `invalid_grant`. Providers that do not implement the method — such as `ProxyOAuthServerProvider`, whose upstream performs the check — keep the current behavior.
