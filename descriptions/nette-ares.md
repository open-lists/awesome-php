Nette ARES fills in a form with data about a Czech company by its registration number (IČO). The customer types eight digits instead of six fields, and the company name, address and VAT number come from the state register ARES. It is an extension for Nette applications that take orders and registrations or issue documents.

## What it returns and does

- The name, VAT number, legal form, address in parts and as a whole, and the dates of establishment and dissolution.
- Search by name from three characters, with at most a hundred results.
- Adding of leading zeros, so that "6947" finds the subject 00006947.
- A check of the registration number without a network call.
- A test whether a company has been dissolved. An outage of the register is not mistaken for it and ends in an exception.

Responses are kept in the Nette cache, for a month by default. A change of address may therefore appear only after the cache expires or is cleared. Searching by address or VAT number is not possible.

## What it needs and how to start

PHP 8.1 and Nette 3.1 or 4. ARES requires no login or key.

```sh
composer require nks-hub/nette-ares
```

The extension adds the service AresClient to the container, and its method findByIco returns an object with the data. Error messages are in Czech. The licence is MIT, and examples are on [GitHub](https://github.com/nks-hub/nette-ares).
