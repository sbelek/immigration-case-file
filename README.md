# Immigration case file

A private, password-encrypted tracker for an immigration journey from Kazakhstan to Canada — work permit → PR → citizenship.

- Lock screen with a password; all data is encrypted in the browser (AES-256-GCM, key from PBKDF2) before it is saved
- "The road so far": editable stages to citizenship, with a shanyrak marker moving from Astana to Ontario
- Next step, grouped task checklists, streak, "Why I'm doing this"
- Task cards with optional blocks: dates, budget with itemised expenses and receipt links, subtasks, custom fields (incl. login + password), links, notes
- Expenses report by year and category
- Days-for-citizenship estimate (1,095-day rule, half-day pre-PR credit up to 365, trips abroad) — an estimate only; always verify with IRCC's Physical Presence Calculator
- Modernist design: Archivo, red accent, square corners, strong 2px rules, animated landscape

Single `index.html`, no build step.

**Storage:** opened from its claude.ai link, the encrypted data syncs between devices. Anywhere else (e.g. GitHub Pages) it is stored encrypted in that browser only.

Personal records, not legal advice.
