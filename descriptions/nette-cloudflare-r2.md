Nette Cloudflare R2 stores the files of an application in Cloudflare R2 instead of on the server's disk. Invoices, photos or videos from users then do not swell every backup, and several servers can reach them. The extension is built on the official AWS SDK for PHP and adds what Nette needs.

## What it does

- Uploads a file directly from a Nette form under a unique name.
- Sends files over 100 MB in parts, reports progress and resumes after an interruption.
- Creates a temporary link for downloading, or for uploading from the browser, valid for at most seven days.
- Works with several buckets, each with its own address and storage class.
- Moves or deletes files after a set time with lifecycle rules.
- Downloads a file from a foreign address and refuses addresses in the internal network.

A Tracy panel shows the operations. Errors have their own exception types, so a missing file can be told from a wrong key.

## What it needs and how to start

PHP 8.1, Nette 3 and a Cloudflare account with an access key for R2. The storage itself is charged by Cloudflare under its own price list.

```sh
composer require nks-hub/nette-cloudflare-r2
```

Keys and the bucket are set in a NEON file. The authors tested the library over the S3 API against MinIO, and a test against real R2 can be run with your own account. The documentation is on [GitHub](https://github.com/nks-hub/nette-cloudflare-r2), and the licence is MIT.
