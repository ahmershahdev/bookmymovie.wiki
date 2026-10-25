# FAQ

**Is there a live demo?**
No. BookMyMovie is a finished portfolio project and isn't hosted. `bookmymovie.ahmershah.dev` is only the configured canonical domain in the SEO files. Run it locally with [[Getting started|Getting-Started]].

**Do I need payment or wallet keys to try it?**
No. Without keys, customers pay at the counter and wallet buttons are hidden. See [[Configuration]].

**Why does nothing get emailed?**
Mail is queued. Run `php artisan queue:work` or the scheduler.

**How do I switch to Urdu?**
Use the language switch in the navbar. Strings live in `resources/js/lang/ur.ts`, keyed by the English text.

**How do I add a film's poster and trailer?**
See [[Film media|Film-Media]].

**Can I use it for a real cinema?**
The code is MIT-licensed. Review the policy pages, set real payment keys, move caches and queues to Redis, and change the seeded admin password first.

**Where are the write-ups?**
See [[Write-ups]].
