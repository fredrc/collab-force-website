# AGENTS.md — collab-force.com website

**Owns:** the CollabForce public website, hosted on GitHub Pages from `docs/` on `main`.

Moved from Hostinger on 2026-12-09. It was already plain HTML/CSS/JS, so `docs/` is the
Hostinger `public_html` as-is (minus `README.md`, which is now this repo's root README).
Local backup: `../hostinger-backups/collab-force.com.zip` (not in git).

- The contact form (`contact.html`, handled in `script.js`) does not send anything anywhere — it
  only shows a message and resets. Same as on Hostinger. Wiring it up needs a form service.
- The WhatsApp link on `contact.html` (`wa.me/919876543210`) looks like a placeholder number.
