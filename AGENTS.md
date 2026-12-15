# AGENTS.md

- Static site, no build step. `netlify.toml` publishes the `public/` directory.
- The whole site lives in `public/index.html`: inline CSS, inline JS, and base64-embedded images. The user supplied it complete, so keep edits minimal and in place.
- Navigation between "views" (home, serviços, quiz, pacotes) is hash-based and handled by the inline script. There are no separate pages.
- All bookings go to WhatsApp links (`wa.me/5531986310896`). There is no backend or form handling.
- Content is in Portuguese (pt-BR).
