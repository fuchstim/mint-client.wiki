# Getting Started

## Installation

To install the mint-client library, run `npm install --save @ftim/mint-client`

## Usage

The MintClient constructor takes the following options:
- `username`, required; The username or email address associated with your Intuit account
- `password`, required; The password for your Intuit account
- `mfaInputProvider`, required; See [here](https://github.com/fuchstim/mint-client/wiki/Client-Constructor-Options#mfainputprovider) for more information
- `sessionStore`, optional; See [here](https://github.com/fuchstim/mint-client/wiki/Client-Constructor-Options#sessionstore) for more information

```typescript
import prompts from 'prompts';
import MintClient from "@ftim/mint-client";

const client = new MintClient({
  username: 'supersaver@gmail.com',
  password: 'supersecurepassword',
  mfaInputProvider: type => prompts({
    type: 'text',
    name: 'value',
    message: `Enter ${type} token:`
  })
    .then(({ value }) => value),
});
```

See [here](https://github.com/fuchstim/mint-client/wiki/Client-Methods) for all available client methods.