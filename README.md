# Awesome PHP

> Open-source PHP frameworks, libraries and tools, with the Nette ecosystem covered in depth.

![Entries](https://img.shields.io/badge/entries-35-blue) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE)

Maintained open-source PHP frameworks, libraries and developer tools with a public repository and an open-source licence. Each entry is a project people install or run. Out of scope: tutorials, books, paid or closed-source products, abandoned packages, application skeletons and complete applications such as CMS or e-commerce systems.

## Contents

- [Nette](#nette)
- [Symfony](#symfony)
- [Laravel](#laravel)
- [Other frameworks](#other-frameworks)
- [Templating](#templating)
- [Databases and ORM](#databases-and-orm)
- [Testing](#testing)
- [Static analysis and code quality](#static-analysis-and-code-quality)
- [Debugging and profiling](#debugging-and-profiling)
- [HTTP and API](#http-and-api)
- [Tools](#tools)
- [Contributing](#contributing)
- [License](#license)

## Nette

The Nette framework, its standalone packages, Contributte and other packages built for Nette.

- [Apitte](https://katalog.nks-hub.cz/en/entries/apitte) - Library for building REST APIs on Nette with attribute-based routing, request mapping, content negotiation and OpenAPI schema generation. · [web](https://contributte.org/packages/contributte/apitte/) · [repo](https://github.com/contributte/apitte) ![stars](https://img.shields.io/github/stars/contributte/apitte?style=flat)
- [Contributte Datagrid](https://katalog.nks-hub.cz/en/entries/contributte-datagrid) - Data grid component for Nette with sorting, filtering, pagination, inline editing, exports and data sources for Doctrine, Nextras ORM, Dibi and Nette Database. · [web](https://contributte.org/packages/contributte/datagrid/) · [repo](https://github.com/contributte/datagrid) ![stars](https://img.shields.io/github/stars/contributte/datagrid?style=flat)
- [Latte](https://katalog.nks-hub.cz/en/entries/latte) - Template engine for PHP that compiles templates to PHP code and escapes output according to the HTML, JavaScript or CSS context it is printed in. · [web](https://latte.nette.org) · [repo](https://github.com/nette/latte) ![stars](https://img.shields.io/github/stars/nette/latte?style=flat)
- [Naja](https://katalog.nks-hub.cz/en/entries/naja) - JavaScript client library for AJAX in Nette applications that redraws snippets, submits forms and links, and keeps browser history in sync. · [web](https://naja.js.org) · [repo](https://github.com/naja-js/naja) ![stars](https://img.shields.io/github/stars/naja-js/naja?style=flat)
- [Nette](https://katalog.nks-hub.cz/en/entries/nette) - PHP web framework made of standalone packages covering presenters, routing, forms, dependency injection, caching and security. · [web](https://nette.org) · [repo](https://github.com/nette/nette) ![stars](https://img.shields.io/github/stars/nette/nette?style=flat)
- [Nette ARES](https://katalog.nks-hub.cz/en/entries/nette-ares) - Nette DI extension that looks up Czech companies in the ARES business register by registration number or name and caches the results. · [web](https://nks-hub.cz/reference/repo-nette-ares) · [repo](https://github.com/nks-hub/nette-ares) ![stars](https://img.shields.io/github/stars/nks-hub/nette-ares?style=flat)
- [Nette BankID](https://katalog.nks-hub.cz/en/entries/nette-bankid) - Nette DI extension for signing users in with Czech BankID over OAuth2 and OpenID Connect, with PKCE, state and nonce checks and a Tracy panel. · [web](https://nks-hub.cz/reference/repo-nette-bankid) · [repo](https://github.com/nks-hub/nette-bankid) ![stars](https://img.shields.io/github/stars/nks-hub/nette-bankid?style=flat)
- [Nette Cloudflare R2](https://katalog.nks-hub.cz/en/entries/nette-cloudflare-r2) - Nette DI extension and PHP client for Cloudflare R2 with uploads, multipart transfers, presigned URLs, lifecycle rules and a Tracy panel. · [web](https://nks-hub.cz/reference/repo-nette-cloudflare-r2) · [repo](https://github.com/nks-hub/nette-cloudflare-r2) ![stars](https://img.shields.io/github/stars/nks-hub/nette-cloudflare-r2?style=flat)
- [Nette Database](https://katalog.nks-hub.cz/en/entries/nette-database) - Database layer for PHP built on PDO, with a query builder called Explorer that loads related rows in batches instead of one query per row. · [web](https://doc.nette.org/en/database) · [repo](https://github.com/nette/database) ![stars](https://img.shields.io/github/stars/nette/database?style=flat)
- [Nette Forms](https://katalog.nks-hub.cz/en/entries/nette-forms) - Form library for PHP where fields and validation rules are defined once and checked both on the server and in the browser by a bundled script. · [web](https://doc.nette.org/en/forms) · [repo](https://github.com/nette/forms) ![stars](https://img.shields.io/github/stars/nette/forms?style=flat)
- [Nette Markdown](https://katalog.nks-hub.cz/en/entries/nette-markdown) - Nette DI extension that registers league/commonmark as a service and adds a markdown filter to Latte, with GitHub Flavored Markdown enabled and raw HTML stripped. · [web](https://nks-hub.cz/reference/repo-nette-markdown) · [repo](https://github.com/nks-hub/nette-markdown) ![stars](https://img.shields.io/github/stars/nks-hub/nette-markdown?style=flat)
- [Nette RUIAN](https://katalog.nks-hub.cz/en/entries/nette-ruian) - Nette DI extension and PHP client for the Czech RUIAN address registry with address validation, municipality search and lookup of address points by region. · [web](https://nks-hub.cz/reference/repo-nette-ruian) · [repo](https://github.com/nks-hub/nette-ruian) ![stars](https://img.shields.io/github/stars/nks-hub/nette-ruian?style=flat)
- [Nette SSO](https://katalog.nks-hub.cz/en/entries/nette-sso) - Nette DI extension for OAuth2 and OpenID Connect login with PKCE, state and nonce checks and mapping of identity provider groups to roles. · [web](https://nks-hub.cz/reference/repo-nette-sso) · [repo](https://github.com/nks-hub/nette-sso) ![stars](https://img.shields.io/github/stars/nks-hub/nette-sso?style=flat)
- [Nettrine ORM](https://katalog.nks-hub.cz/en/entries/nettrine-orm) - Integration of Doctrine ORM into the Nette dependency injection container, configured in NEON files and shipped with console commands. · [web](https://contributte.org/packages/contributte/doctrine-orm.html) · [repo](https://github.com/contributte/doctrine-orm) ![stars](https://img.shields.io/github/stars/contributte/doctrine-orm?style=flat)
- [Tracy](https://katalog.nks-hub.cz/en/entries/tracy) - Debugging tool for PHP with an error screen showing source code and call stack, a debug bar with panels, variable dumps and error logging in production. · [web](https://tracy.nette.org) · [repo](https://github.com/nette/tracy) ![stars](https://img.shields.io/github/stars/nette/tracy?style=flat)

## Symfony

The Symfony framework and bundles built for it.

- [Symfony](https://katalog.nks-hub.cz/en/entries/symfony) - PHP framework and a set of decoupled components for HTTP handling, routing, dependency injection, console commands, forms and messaging. · [web](https://symfony.com) · [repo](https://github.com/symfony/symfony) ![stars](https://img.shields.io/github/stars/symfony/symfony?style=flat)

## Laravel

The Laravel framework and packages built for it.

- [Laravel](https://katalog.nks-hub.cz/en/entries/laravel) - PHP framework that ships the Eloquent ORM, Blade templates, queues, scheduled tasks, event broadcasting and the Artisan command line. · [web](https://laravel.com) · [repo](https://github.com/laravel/framework) ![stars](https://img.shields.io/github/stars/laravel/framework?style=flat)

## Other frameworks

Full-stack and micro frameworks outside the three ecosystems above.

- [CakePHP](https://katalog.nks-hub.cz/en/entries/cakephp) - PHP framework built around naming conventions, with its own ORM, validation, database migrations and the Bake console for code generation. · [web](https://cakephp.org) · [repo](https://github.com/cakephp/cakephp) ![stars](https://img.shields.io/github/stars/cakephp/cakephp?style=flat)
- [Slim](https://katalog.nks-hub.cz/en/entries/slim) - PHP micro framework with a router, PSR-7 requests and responses, PSR-15 middleware and support for any PSR-11 dependency injection container. · [web](https://www.slimframework.com) · [repo](https://github.com/slimphp/Slim) ![stars](https://img.shields.io/github/stars/slimphp/Slim?style=flat)

## Templating

Template engines that are not tied to one framework. Latte is listed under Nette.

- [Plates](https://katalog.nks-hub.cz/en/entries/plates) - Template system that uses plain PHP as its template language and adds layouts, sections, escaping helpers and extensions. · [web](https://platesphp.com) · [repo](https://github.com/thephpleague/plates) ![stars](https://img.shields.io/github/stars/thephpleague/plates?style=flat)
- [Twig](https://katalog.nks-hub.cz/en/entries/twig) - Template engine for PHP with template inheritance, automatic output escaping, a sandbox mode and extensible tags, filters and functions. · [web](https://twig.symfony.com) · [repo](https://github.com/twigphp/Twig) ![stars](https://img.shields.io/github/stars/twigphp/Twig?style=flat)

## Databases and ORM

Database layers, object-relational mappers and query builders.

- [Doctrine ORM](https://katalog.nks-hub.cz/en/entries/doctrine-orm) - Object-relational mapper for PHP based on the data mapper pattern, with a unit of work, the DQL query language and schema tools. · [web](https://www.doctrine-project.org/projects/orm.html) · [repo](https://github.com/doctrine/orm) ![stars](https://img.shields.io/github/stars/doctrine/orm?style=flat)
- [Nextras ORM](https://katalog.nks-hub.cz/en/entries/nextras-orm) - Object-relational mapper for PHP with entities, repositories and collections that loads relationships in batches and ships a Nette extension. · [web](https://nextras.org/orm) · [repo](https://github.com/nextras/orm) ![stars](https://img.shields.io/github/stars/nextras/orm?style=flat)

## Testing

Test frameworks and runners.

- [Nette Tester](https://katalog.nks-hub.cz/en/entries/nette-tester) - Unit testing tool for PHP that runs every test file in its own process, executes them in parallel and reports code coverage. · [web](https://tester.nette.org) · [repo](https://github.com/nette/tester) ![stars](https://img.shields.io/github/stars/nette/tester?style=flat)
- [Pest](https://katalog.nks-hub.cz/en/entries/pest) - Testing framework for PHP built on PHPUnit with a function-based syntax, an expectation API, architecture tests and parallel runs. · [web](https://pestphp.com) · [repo](https://github.com/pestphp/pest) ![stars](https://img.shields.io/github/stars/pestphp/pest?style=flat)
- [PHPUnit](https://katalog.nks-hub.cz/en/entries/phpunit) - Unit testing framework for PHP with assertions, data providers, test doubles and code coverage reports. · [web](https://phpunit.de) · [repo](https://github.com/sebastianbergmann/phpunit) ![stars](https://img.shields.io/github/stars/sebastianbergmann/phpunit?style=flat)

## Static analysis and code quality

Static analysers, automated refactoring and coding standard tools.

- [PHP CS Fixer](https://katalog.nks-hub.cz/en/entries/php-cs-fixer) - Command-line tool that reformats PHP code to a chosen coding standard such as PER-CS or the Symfony style, with configurable rule sets. · [web](https://cs.symfony.com) · [repo](https://github.com/PHP-CS-Fixer/PHP-CS-Fixer) ![stars](https://img.shields.io/github/stars/PHP-CS-Fixer/PHP-CS-Fixer?style=flat)
- [PHPStan](https://katalog.nks-hub.cz/en/entries/phpstan) - Static analyser for PHP that finds type errors and dead code without running the program, with rule levels and extensions for frameworks. · [web](https://phpstan.org) · [repo](https://github.com/phpstan/phpstan) ![stars](https://img.shields.io/github/stars/phpstan/phpstan?style=flat)
- [Rector](https://katalog.nks-hub.cz/en/entries/rector) - Command-line tool that upgrades code to newer PHP versions, migrates between framework versions and applies automated refactorings from rule sets. · [web](https://getrector.com) · [repo](https://github.com/rectorphp/rector) ![stars](https://img.shields.io/github/stars/rectorphp/rector?style=flat)

## Debugging and profiling

Debuggers and profilers. Tracy is listed under Nette.

- [SPX](https://katalog.nks-hub.cz/en/entries/spx) - Profiling extension for PHP with a built-in web interface that shows timelines and flame graphs and needs no changes to application code. · [repo](https://github.com/NoiseByNorthwest/php-spx) ![stars](https://img.shields.io/github/stars/NoiseByNorthwest/php-spx?style=flat)
- [Xdebug](https://katalog.nks-hub.cz/en/entries/xdebug) - PHP extension for step debugging from an IDE, stack traces, profiling into Cachegrind files, code coverage and function traces. · [web](https://xdebug.org) · [repo](https://github.com/xdebug/xdebug) ![stars](https://img.shields.io/github/stars/xdebug/xdebug?style=flat)

## HTTP and API

HTTP clients and frameworks for building APIs.

- [API Platform](https://katalog.nks-hub.cz/en/entries/api-platform) - Framework for REST and GraphQL APIs on Symfony or Laravel that derives endpoints, OpenAPI documentation and an admin interface from PHP classes. · [web](https://api-platform.com) · [repo](https://github.com/api-platform/api-platform) ![stars](https://img.shields.io/github/stars/api-platform/api-platform?style=flat)
- [Guzzle](https://katalog.nks-hub.cz/en/entries/guzzle) - HTTP client for PHP with synchronous and asynchronous requests, a middleware stack and PSR-7 and PSR-18 compatibility. · [web](https://docs.guzzlephp.org/en/stable/) · [repo](https://github.com/guzzle/guzzle) ![stars](https://img.shields.io/github/stars/guzzle/guzzle?style=flat)

## Tools

Dependency management, build and deployment tools.

- [Composer](https://katalog.nks-hub.cz/en/entries/composer) - Dependency manager for PHP that resolves package versions, installs them from Packagist or private repositories and generates an autoloader. · [web](https://getcomposer.org) · [repo](https://github.com/composer/composer) ![stars](https://img.shields.io/github/stars/composer/composer?style=flat)
- [Deployer](https://katalog.nks-hub.cz/en/entries/deployer) - Deployment tool written in PHP that runs recipes over SSH and switches releases through symlinked directories, with rollback to earlier releases. · [web](https://deployer.org) · [repo](https://github.com/deployphp/deployer) ![stars](https://img.shields.io/github/stars/deployphp/deployer?style=flat)

## Contributing

One project is one JSON file in `entries/`. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to propose one, and [AGENTS.md](AGENTS.md) holds the file format and the rules for people and coding agents.
This README is generated after every merge, so changes made to it by hand are overwritten.

Every entry is also published in the [NKS Hub catalog](https://katalog.nks-hub.cz), and each project name above links to its catalog page.

## License

[CC0 1.0 Universal](LICENSE). The list data is dedicated to the public domain. The icons in `icons/` belong to their projects; CC0 does not cover them.
