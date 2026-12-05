---
title: Send a push notification
weight: 20
description: Push an alert to all of a person's browsers, and let your site's notification settings decide which alerts are allowed.
doc_type: how-to
---

You end up with alerts pushed to a person's browsers, only when they have a subscription and your settings allow that kind of alert.

## Before you start

- [Web push set up](/docs/packages/push/set-up-web-push/), with at least one subscribed browser.
- Any user model. It needs no trait.

## Steps

1. Send an alert:

   ```php
   use Filagora\Push\Enums\PushCategory;
   use Filagora\Push\Services\PushNotifier;

   app(PushNotifier::class)->send(
       $user,
       PushCategory::MENTION,
       'Ada mentioned you',
       'Have you seen the new build?',
       url('/threads/42#post-7'),
       tag: 'thread-42',
   );
   ```

   The categories are `MENTION`, `THREAD_UPDATE` and `PRIVATE_MESSAGE`. The `tag` lets a newer alert replace an older one with the same tag. The push goes out on the queue, so a queue worker must be running.

2. Let your settings decide. A person with no subscription gets no push whatever you do. Beyond that, `PushPreferences` says whether they want this kind of alert, and the default allows every kind. Bind your own to read your site's notification settings:

   ```php
   use Filagora\Push\Contracts\PushPreferences;
   use Filagora\Push\Enums\PushCategory;
   use Illuminate\Contracts\Auth\Authenticatable;

   final class SitePushPreferences implements PushPreferences
   {
       public function allows(Authenticatable $user, PushCategory $category): bool
       {
           return $user->push_enabled && $category !== PushCategory::THREAD_UPDATE;
       }
   }
   ```

   ```php
   $this->app->bind(PushPreferences::class, SitePushPreferences::class);
   ```

   With `filagora/filagora-notifications` installed, its bridge answers this question from the person's choices unless you bind your own.

3. Expect expired subscriptions to clear themselves. A browser the push service reports as expired is dropped, and each delivery moves the subscription's `last_used_at` forward.

## Check it worked

With the queue worker running, the browser shows the alert, and clicking it opens the address you passed. For a person with no subscription, or when `PushPreferences` refuses, nothing is sent.

## Related

- [Set up web push](/docs/packages/push/set-up-web-push/)
- [Use the built-in alerts and tidy up](/docs/packages/push/use-the-built-in-alerts-and-tidy-up/)
- [Push package reference](/docs/packages/push/)
