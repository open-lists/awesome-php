Nette RUIAN compares a Czech address from a form with the state address register RÚIAN before it is saved. When the customer makes a typo, it offers the nearest real address with a measure of the match. It is for online shops and other Nette applications whose parcels come back because of a wrong address.

## Two ways to enter an address

- The user types the address, and the library returns an exact match, a possible match, or nothing found.
- The user picks the address step by step: region, municipality, street and number.

The municipality field has an autocomplete that needs no database of its own. The library downloads the list of municipalities, sorts it by the Czech alphabet and caches it. An address that was found has a permanent number in the register, which is worth storing instead of the text.

## Where the data comes from

The library does not ask the authority directly. It uses [RUIAN API](https://ruian.fnx.io), a service of another operator with a simpler interface to the register's data. The key is free and limited to 1,000 requests an hour, and the operator guarantees neither availability nor correctness. Repeated queries come from the cache, for 24 hours by default. An exhausted limit has its own exception, so the application can accept the address and check it later.

## What it needs and how to start

PHP 8.2, Nette 3.1 and an API key.

```sh
composer require nks-hub/nette-ruian
```

Examples of both ways are on [GitHub](https://github.com/nks-hub/nette-ruian). The licence is MIT.
