# OAuth2 Proxy on TOS privacy policy

The NAS administrator operates the proxy and controls its configuration, credentials, logs, and backups.

## Processing and storage

OAuth2 Proxy handles HTTP requests, authentication credentials, cookies, tokens, and identity claims as configured. The application data directory mounted at `/config` contains settings, the generated local test credentials and the cookie signing secret. Users' browsers hold session cookies in the default storage mode. Operational logs can include client addresses, usernames and requested paths. Avoid sharing unredacted logs.

## Sharing and external services

The starter proxy serves a loopback-only local sample. When configured for OAuth or OpenID Connect, authentication involves the chosen identity provider, and the gateway forwards authorized requests to the configured upstream. Those services process data according to their own policies. Installation and updates can contact the TOS platform, GitHub Releases, Quay and Docker Hub for the package and container images.

## Retention and data requests

The NAS administrator manages local data, forwarding rules, credentials, session expiry and backups. Users may remove local session cookies from their browsers. Confirm the application data directory and TOS uninstall options before removing configuration. For packaging support, use this repository's issue tracker and omit private request data, credentials and cookies.
