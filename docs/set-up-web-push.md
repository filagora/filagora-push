---
title: Set up web push
weight: 10
description: Install the package, create your VAPID keys, and add the routes and scripts that store a browser's push subscription.
doc_type: how-to
---

You end up with browsers able to subscribe to push alerts on your site, with each subscription stored for the signed-in person.

## Before you start

- `filagora/filagora-push` installed, with its migrations run or adopted. Use this package's migration instead of the one the sending package publishes.
- Your site served over HTTPS, because browsers allow push only on secure pages.
- A signed-in user.

## Steps

1. Create your VAPID keys and set the contact:

   ```bash
   php artisan vendor:publish --provider="NotificationChannels\WebPush\WebPushServiceProvider" --tag=config
   php artisan webpush:vapid
   ```

   The second command writes `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY` to your `.env`. Add a contact as `VAPID_SUBJECT`, for example a `mailto:` address you read.

2. Add a route that stores a subscription. The route is yours, so you decide where it lives and who may call it:

   ```php
   use Filagora\Push\Exceptions\PushRefused;
   use Filagora\Push\Services\PushSubscriptions;

   Route::post('/push/subscribe', function (Request $request, PushSubscriptions $subscriptions) {
       try {
           $subscriptions->store(
               $request->user(),
               $request->input('endpoint'),
               $request->input('keys.p256dh'),
               $request->input('keys.auth'),
               $request->input('contentEncoding'),
               $request->userAgent(),
           );
       } catch (PushRefused $e) {
           return response()->json(['reason' => $e->reason->value], 422);
       }

       return response()->noContent();
   })->middleware('auth');
   ```

   `store()` keeps this browser's subscription for the person, refreshes it if it is already there, and moves it if someone else was using the browser. The endpoint is checked before it is kept: it must belong to a known browser push service in `allowed_hosts`, be https on the default port, and contain nothing a URL parser and an HTTP client could read differently. A refusal is a `PushRefused` whose `reason` is a `PushRefusal`.

3. Subscribe from the page:

   ```js
   const registration = await navigator.serviceWorker.register('/sw.js');
   const subscription = await registration.pushManager.subscribe({
       userVisibleOnly: true,
       applicationServerKey,
   });

   await fetch('/push/subscribe', {
       method: 'POST',
       headers: { 'Content-Type': 'application/json', 'X-CSRF-TOKEN': csrfToken },
       body: JSON.stringify(subscription.toJSON()),
   });
   ```

   `applicationServerKey` is your public VAPID key.

4. Show the message in the service worker, and open the alert's address on click:

   ```js
   self.addEventListener('push', (event) => {
       const data = event.data.json();
       event.waitUntil(self.registration.showNotification(data.title, { body: data.body, tag: data.tag, data: data.data }));
   });

   self.addEventListener('notificationclick', (event) => {
       event.notification.close();
       event.waitUntil(clients.openWindow(event.notification.data.url));
   });
   ```

5. Handle a browser that renews its subscription. The service worker's `pushsubscriptionchange` has no page and no session token, so post the old and new endpoints to a route that calls `resync()`:

   ```php
   $subscriptions->resync($user, $request->input('old_endpoint'), $request->input('endpoint'), $request->input('keys.p256dh'), $request->input('keys.auth'));
   ```

   It accepts a request only if the old endpoint is already on file for that person, so a forged request cannot plant an endpoint on someone else's account.

## Check it worked

After subscribing, `app(PushSubscriptions::class)->hasAny($user)` returns `true`. Use `for($user)` to list the person's browsers and `remove($user, $endpoint)` to take one away.

## Related

- [Send a push notification](/docs/packages/push/send-a-push-notification/)
- [Push package reference](/docs/packages/push/)
