GOV.UK One Login allows both manual entry of your public key and a JWKS endpoint to query. It is considered best practice to provide a JWKS endpoint since this allows for easier key management (including key rotation which requires multiple keys to be presented simultaneously during the process).

To add a JWKS endpoint to your application, add the following method to your authentication controller:

```ruby
def jwks
  respond_to do |format|
    format.json do
      govuk_one_login_jwk = JWT::JWK.new(
        OpenSSL::PKey::RSA.new(ENV["GOVUK_ONE_LOGIN_PRIVATE_KEY"]),
        { alg: "RS256", use: "sig" },
        kid_generator: JWT::JWK::Thumbprint,
      )
      jwks = JWT::JWK::Set.new(govuk_one_login_jwk).export
      render json: jwks
    end
    format.any { render plain: "JSON requests only", status: :unsupported_media_type }
  end
end
```

Then, add a route:

`get "/.well-known/jwks.json", to: "omniauth#jwks"`

Remember to replace `omniauth` with the name of your controller, if different.