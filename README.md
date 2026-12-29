# Tracking My Life v2.0.1
Local-first 2027 goal, habit, task, calendar and journal PWA. Lives at the existing GitHub Pages URL. All personal records are stored locally; optional AES-GCM passcode encryption uses PBKDF2. JSON exports are readable and unencrypted; CSV is for analysis. Legacy v1 data is migrated in place (events become dated tasks, bingo is retained in legacy exports only). No remote account or automatic cross-device sync. Janus is an offline rule-based companion, not a generative AI model. Weather/news/market feeds, external calendar integration, and reliable background push notifications are not yet connected. In-app timed reminders require an open app. Annual statistics are collected locally for future Wrapped.
To release a new version, bump VERSION in app.js and CACHE in sw.js, commit to main. GitHub Pages serves the root.

## v2.0.1
Equal-size accent swatches, native iOS date/time field sizing, December 2026 early-start support (2027 remains the main tracking year), and a full-bleed high-resolution app icon. Existing local storage and encryption unchanged.

## Next update — pending (not implemented)
- Habit recurrence: rename “Every N days” to “Every X days” / “Repeat every [number] days”; display the actual interval (e.g. Every 2 days) on habit cards and details instead of the generic label.
- Specific weekdays: show the selected days on habit cards and details using SUN, MON, TUE, WED, THU, FRI, SAT abbreviations (e.g. MON, THU), instead of “Specific weekdays”. Keep interval-based recurrence separate because it can shift weekdays each week.
- Bottom navigation: increase the maximum from five to six total tabs, retaining Home and Profile as mandatory and allowing up to four optional tabs. Ensure a six-tab layout fits on iPhone without truncation or overflow.
