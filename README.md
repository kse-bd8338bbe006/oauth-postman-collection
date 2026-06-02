# OAuth 2.0 Postman Collections

Postman collections for OAuth 2.0 flows against Keycloak in the KSE API Security lab environment.

## Collections

### Authorization Code Flow with PKCE

**File:** `oauth2-auth-code-flow.postman_collection.json`

Full browser-less Authorization Code flow for a public client (SPA). Four steps:

1. **GET /auth** -- sends the authorization request with PKCE parameters. Parses the Keycloak login form action URL from the HTML response.
2. **POST credentials** -- submits username/password to Keycloak's login form. Captures the 302 redirect and extracts the authorization code from the Location header.
3. **POST /token** -- exchanges the authorization code + code_verifier for access_token, id_token, and refresh_token.
4. **GET /api/notes** -- calls the API with the access token as a Bearer token.

All steps chain automatically via collection variables.

**Default config:** realm `api-security`, client `spa-token-demo`, user `student`/`student`.

### Client Credentials Flow

**File:** `oauth2-client-credentials-flow.postman_collection.json`

Machine-to-machine authentication for a confidential client. No user involved.

1. **POST /token** -- authenticates with client_id + client_secret, receives an access token.
2. **GET /api/notes** -- calls the API with the Bearer token.
3. **POST /token/introspect** -- introspects the token at Keycloak's RFC 7662 endpoint.

**Setup:** requires a confidential client in Keycloak with Client authentication ON and Service accounts roles ON. Set `client_id` and `client_secret` in the collection variables.

## Lab Environment

- Keycloak: `https://keycloak.192.168.50.10.nip.io`
- SPA + API: `https://spa-token-demo.192.168.50.10.nip.io`
- Realm: `api-security`

## Import

In Postman: File -> Import -> select the `.postman_collection.json` file.
