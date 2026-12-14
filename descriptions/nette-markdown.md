Nette Markdown converts Markdown to HTML and adds a filter for it to Latte templates. It is for applications where people outside the editorial team write text, such as comments, seller descriptions or help desk replies. They get tables and lists, but HTML or a link with a script does not reach the page.

## What it does

- The filter `{$text|markdown}` always strips HTML from the input and blocks javascript: links. The configuration cannot change that.
- The filter markdownRaw follows the configuration exactly and is meant only for text from your own editors.
- Tables, task lists, strikethrough and automatic links work as on GitHub.
- Footnotes, a table of contents, heading anchors, highlighting, typographic quotes and attributes of external links can be switched on.
- The converter is also the service MarkdownConverter for presenters and your own classes. It works without Nette as well.

A typo in the name of an extension stops the application at startup and lists the known names.

## What it needs and how to start

PHP 8.2, nette/di 3.1, Latte 3 and league/commonmark 2.8, which Composer installs with it.

```sh
composer require nks-hub/nette-markdown
```

One line in config.neon registers it. All settings are described in the README on [GitHub](https://github.com/nks-hub/nette-markdown), and the licence is MIT.
