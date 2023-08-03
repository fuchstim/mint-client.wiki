## `username`
**required;** The username or email used to sign into your Intuit account

## `password`
**required;** The password used to sign into your Intuit account

## `otpProviders`
**required;** A list of providers that will return a one-time-password when requested during the initial sign-in process. Read more [here](https://github.com/fuchstim/mint-client/wiki/One-Time-Passwords) about the different OTP token types.

## `sessionStore`
**optional;** A class implementing `ISessionStore`. Effectively a key-value store to persist and retrieve various information related to the current authentication session (e.g. authorization and refresh tokens). Defaults to `EncryptedFileSessionStore` using the above username & password as credentials.

