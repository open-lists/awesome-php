Nette SSO signs users in to a Nette application with an account from a central system. A company then needs no separate passwords for the website administration, the warehouse and the internal wiki, and blocking the account at the identity provider closes all of them. The extension is written against Authentik and uses standard OAuth2 and OpenID Connect.

## What it adds to the application

- The redirect to the login page and the handling of the return.
- A Nette identity with the user's name, e-mail, picture and groups.
- A conversion of groups to roles by your own map. Users without a matching group get the role viewer.
- A separate check of which groups may enter the administration.
- Protection with state, nonce and PKCE. One return cannot be used twice.

## What to keep in mind

The signature of the ID token is not verified; the token comes directly from the provider over TLS. The authors have not tried a provider other than Authentik. It would have to send the groups in the field groups.

## What it needs and how to start

PHP 8.1 to 8.4 and Nette 3. At the provider you create a client with the return address of the application.

```sh
composer require nks-hub/nette-sso
```

The client ID and secret, the return address and three provider addresses go into a NEON file. If any of them is missing, the application does not start. An example configuration is on [GitHub](https://github.com/nks-hub/nette-sso), and the licence is MIT.
