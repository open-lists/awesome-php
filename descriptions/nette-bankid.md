Nette BankID verifies the identity of a user through their Czech internet banking. The application redirects them to the BankID page, where they choose their bank, sign in and confirm which data to hand over. It is useful where an account created with any e-mail address is not enough, for example for an application to rent a flat.

## What the application receives

- The name, e-mail, date of birth, phone number and a permanent identifier of the person.
- Other data, such as an address, when the request is extended.
- The level of assurance. The extension asks for LOA3 and for a new login each time.
- A Tracy panel with the progress and time of each step. It shows personal data, so it belongs in development only.

State, nonce and PKCE are checked. Storing users is left to the application; the extension has no tables of its own.

## What is missing so far

The signature of the ID token is not verified; the token comes directly from BankID over TLS. The authors have not tried the extension with the login of a real person, because that requires contractual access. Slovakia has no BankID service.

## What it needs and how to start

PHP 8.1 to 8.4, Nette 3 or 4 and an account at [developer.bankid.cz](https://developer.bankid.cz). Production use needs a contract with BankID, and a sandbox is available for testing.

```sh
composer require nks-hub/nette-bankid
```

The configuration and an example of storing a user are on [GitHub](https://github.com/nks-hub/nette-bankid). The licence is MIT.
