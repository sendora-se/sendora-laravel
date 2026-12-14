# Changelog

## 2.0.2

- The README says that each release requires `sendora/sendora-php`
  within the major it was tested with. It no longer says from 1.0.0, since
  the package requires 1.5 or newer. No code changes.

## 2.0.1

- The README says that Sendora handles transactional email, broadcasts and
  inbound email, not transactional email alone. No code changes.

## 2.0.0

- Each mail of a queued job goes under an idempotency key made from the
  job's id and the mail's place in the job. So when Laravel's queue
  retries the job, a mail that went out on an earlier attempt is not sent
  again, and `MessageSent` carries the first message's id again. A mail
  that comes out different on the retry goes as a new message, as before.
  The setting `job_idempotency` set to false turns this off.
- This changes a default, so it comes in a new major version. To
  upgrade, run `composer require sendora/sendora-laravel:^2.0`. No code
  changes. Turn `job_idempotency` off only if a job of yours sends the
  same mail again on purpose on a later attempt, or if a listener of
  `MessageSent` cannot take the same message id twice.
- The package requires `illuminate/queue` and `symfony/mime`, which every
  Laravel app has.

## 1.5.1

- The package installs in a Laravel 13 app that has Guzzle 8, since it now
  takes `guzzlehttp/psr7` 3 as well as 2. Before, `composer require` failed
  there unless `-W` took Guzzle back to 7. No code changes.

## 1.5.0

- Laravel Boost's guidelines and a skill, `sendora`, for coding agents. Choose
  the package in `php artisan boost:install`, and Boost gives the agent the
  rules of the README. No code changes.

## 1.4.0

- A Laravel event, `RecipientOptedOut`, for the `tracking_opted_out` webhook. It
  requires `sendora/sendora-php` 1.5.0 or a later 1.x release.

## 1.3.0

- The container holds `TrackingOptOuts`, and the facade has `trackingOptOuts()`,
  for a server's not-tracked list. It requires `sendora/sendora-php` 1.4.0 or a
  later 1.x release.

## 1.2.0

- Two Laravel events, `MessageOpened` and `LinkClicked`, for the `opened` and
  `clicked` webhooks. They require `sendora/sendora-php` 1.3.0 or a later 1.x
  release.

## 1.1.0

- The container holds `TrackingDomains`, the resource of the account client
  that adds, lists, reads, checks and removes tracking domains. It requires
  `sendora/sendora-php` 1.1.0 or a later 1.x release.

## 1.0.0

- The first stable release. From 1.0.0 on, only a new major version
  breaks code written for the one before it: a renamed or removed
  class, method, setting or event, or a changed default. A minor adds
  them, and a patch fixes a bug. No code changes from 0.2.0.
- It requires `sendora/sendora-php` 1.0.0 or a later 1.x release, so
  each minor of the SDK reaches the app without a new release here.

## 0.2.0

- Requires `sendora/sendora-php` 0.11, which removes the error code
  `unpaid_limit_reached` and its amounts. Nothing in this package used
  them.

## 0.1.0

- `SendoraServiceProvider`, which Laravel finds by itself, puts the
  server client, the account client and each of their resources in the
  container, built on first use from `config/sendora.php` with Laravel's
  logger. `php artisan vendor:publish --tag=sendora-config` publishes
  the settings.
- The `Sendora` facade reaches each resource of the server client, as in
  `Sendora::email()->send(...)`.
- `MAIL_MAILER=sendora` sends Laravel's mail through the API, with the
  SDK's driver, without an entry in `config/mail.php`. A mailable's tags
  and metadata become Sendora's. A mailer of its own may set `token`,
  `base_url` and `stream`. `SENDORA_STREAM` sets the stream of mail sent
  with the package's own key.
- Once `SENDORA_WEBHOOK_SECRET` is set, the route `POST /sendora/webhook`
  checks each delivery's signature and fires a Laravel event for its
  webhook, such as `MessageBounced` or `InboundEmailReceived`. A listener
  of `WebhookReceived` hears them all. A bad or stale signature gets a
  400, and a listener that throws a 500, which Sendora retries. The
  route's path, domain and middleware are settings. Several secrets may be
  set, separated by commas.
