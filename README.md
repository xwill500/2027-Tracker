# Tracking My Life v2.0.2
Local-first 2027 goal, habit, task, calendar and journal PWA. Lives at the existing GitHub Pages URL. All personal records are stored locally; optional AES-GCM passcode encryption uses PBKDF2. JSON exports are readable and unencrypted; CSV is for analysis. Legacy v1 data is migrated in place (events become dated tasks, bingo is retained in legacy exports only). No remote account or automatic cross-device sync. Janus is an offline rule-based companion, not a generative AI model. Weather/news/market feeds, external calendar integration, and reliable background push notifications are not yet connected. In-app timed reminders require an open app. Annual statistics are collected locally for future Wrapped.
To release a new version, bump VERSION in app.js and CACHE in sw.js, commit to main. GitHub Pages serves the root.

## v2.0.1
Equal-size accent swatches, native iOS date/time field sizing, December 2026 early-start support (2027 remains the main tracking year), and a full-bleed high-resolution app icon. Existing local storage and encryption unchanged.

## v2.0.2
- Habit recurrence labels show actual selected weekdays (SUN, MON, TUE, WED, THU, FRI, SAT) and actual intervals (e.g. Every 2 days), including in habit details. Weekly quotas show their frequency. The interval editor uses clearer wording. Existing schedules are unchanged.
- Bottom navigation supports six total tabs: mandatory Home and Profile plus up to four selectable and reorderable tabs.
