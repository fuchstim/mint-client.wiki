## `CAPTCHA_TOKEN`
Sometimes, Intuit requires you to solve a captcha before continuing the authentication procedure. To acquire the required token, you have two options:

### 1. Use the included `requestCaptchaToken` helper
This spins up a lightweight express server on a specified host and port, serving the captcha page and intercepting the response callback. The following options are supported:
- `timeoutMs`, optional (default: `60,000`); the authentication procedure will fail if no successful callback is received within this timeframe
- `port`, optional (default: `8080`); the port on which the captcha page will be served
- `host`, optional (default: `localhost`); the host on which the captcha page will be served

### 2. Obtain the captcha token manually
Firstly, assemble the url to access the captcha page. The base URL is `https://accounts.intuit.com/recaptcha-native.html`, and requires the following query-string parameters:
- `offering_id`; should equal `Intuit.ifs.mint.3`
- `locale`; should equal `en-ca`
- `redirect_url`; after solving the captcha, the user will be redirected to this URL (including the `captcha_token` query-string param). My testing indicated the protocol, hostname, or port of this URL are not validated, however the path needs to be exactly `/nativeredirect/v1`.

A valid captcha page URL might be: `https://accounts.intuit.com/recaptcha-native.html?offering_id=Intuit.ifs.mint.3&locale=en-ca&redirect_url=https://example.com/nativeredirect/v1`. On successful completion, the user would be redirected to `https://example.com/nativeredirect/v1?captcha_token=<the token we need>`


## `TOTP`
If you configured TOTP on your Intuit account, you can generate this token using the secret generated during setup (e.g. using the [totp-generator library](https://www.npmjs.com/package/totp-generator)).

## `SMS_OTP`
mint-client will automatically request the token to be sent to the primary number configured on your Intuit account. Retrieval and input of this code can be manual, or automated using a Twilio number.

## `EMAIL_OTP`
mint-client will automatically request the token to be sent to the email address configured on your Intuit account. Retrieval and input of this code can be manual or automated using e.g. the [imap library](https://www.npmjs.com/package/imap)