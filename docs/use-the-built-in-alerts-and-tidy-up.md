---
title: Use the built-in alerts and tidy up
weight: 30
description: Turn on the push alerts for forum mentions, thread updates and private messages, and remove old subscriptions on a schedule.
doc_type: how-to
---

You end up with push alerts for mentions, followed threads and private messages that open the right page, and with unused subscriptions removed on a schedule.

## Before you start

- [Web push set up](/docs/packages/push/set-up-web-push/).
- `filagora/filagora-forums` for mention and thread alerts, and `filagora/filagora-messages` for private message alerts. Neither knows anything about push: this package listens to the events they already fire.

## Steps

1. Choose which alerts are on. In `config/filagora-push.php`, all three are on by default:

   ```php
   'listen' => [
       'mentions' => true,
       'thread_updates' => true,
       'messages' => true,
   ],
   ```

2. Name your thread and conversation routes, so a push opens the right page. Without them the alert opens the email routes of those packages, or the site root:

   ```php
   'routes' => [
       'thread' => 'threads.show',
       'conversation' => 'conversations.show',
   ],
   ```

   Set `icon` and `badge` in the same file to brand the notification.

3. Review the list of push services. `allowed_hosts` is the list of browser push services an endpoint may belong to. A host matches exactly or by a `*.` wildcard. Add to the list only for a service you trust, because the endpoint is requested when a push is sent.

4. Schedule the clean-up:

   ```php
   Schedule::command('filagora:push:prune-stale')->daily();
   ```

   It deletes subscriptions unused for `prune_days` (180 by default). Use `--days=` to change the window for one run and `--dry-run` to see what would go. Core's retention run does the same.

## Check it worked

Mention someone in a forum post, or send them a private message, while they have a subscribed browser: the alert arrives and opens the page you named. `php artisan filagora:push:prune-stale --dry-run` lists what the next run would remove.

## Related

- [Send a push notification](/docs/packages/push/send-a-push-notification/)
- [Push package reference](/docs/packages/push/)
