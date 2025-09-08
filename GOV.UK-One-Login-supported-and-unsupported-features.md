The following GOV.UK One Login features are supported:

* OpenID discovery
* JWT-secured authorisation request (JAR)
* Private key JWT client authentication method
* ES256 and RS256 (as of v1.6.0) signing algorithm for ID tokens
* Full ID token validation
* PKCE (as of v1.1.0)
* Back-channel logout token validation (as of v1.2.0)

The following GOV.UK One Login features are **not yet** supported:

* Separate authorisation requests when requesting both authentication and identity verification
* Identity claims
* Max age

There are no plans to support:

* Client secret client authentication method (this is a backwards-compatibility feature for platforms that cannot use Private key JWT)