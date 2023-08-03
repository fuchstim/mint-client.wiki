# Getting Started

## Installation

To install the mint-client library, run `npm install --save @ftim/mint-client`

## Usage

The MintClient constructor takes the following options:
- `username`, required; The username or email address associated with your Intuit account
- `password`, required; The password for your Intuit account
- `otpProviders`, required; See [here](https://github.com/fuchstim/mint-client/wiki/Client-Constructor-Options#otpproviders) for more information
- `sessionStore`, optional; See [here](https://github.com/fuchstim/mint-client/wiki/Client-Constructor-Options#sessionstore) for more information

```typescript
import MintClient, { EOTPType, OTPProviders } from '@ftim/mint-client';

const client = new MintClient({
  username: 'supersaver',
  password: 'supersecurepassword',
  otpProviders: {
    [EOTPType.CAPTCHA_TOKEN]: new OTPProviders.CaptchaOTPProvider(),
    [EOTPType.TOTP]: new OTPProviders.TOTPProvider('TOTPSECRET'),
    [EOTPType.EMAIL_OTP]: new OTPProviders.EmailOTPProvider({
      host: 'imap.gmail.com',
      port: 993,
      auth: {
        user: 'supersaver@gmail.com',
        pass: 'supersecurepassword',
      },
    }),
  },
});
```

See [here](https://github.com/fuchstim/mint-client/wiki/Client-Methods) for all available client methods.