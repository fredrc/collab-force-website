# AGENTS.md — collab-force.com website

**Owns:** the CollabForce public website, hosted on GitHub Pages from `docs/` on `main`.

Moved from Hostinger on 2026-12-09. It was already plain HTML/CSS/JS, so `docs/` is the
Hostinger `public_html` as-is (minus `README.md`, which is now this repo's root README).
Local backup: `../hostinger-backups/collab-force.com.zip` (not in git).

- The contact form (`contact.html`, handled in `script.js`) does not send anything anywhere — it
  only shows a message and resets. Same as on Hostinger. Wiring it up needs a form service.
- The WhatsApp link on `contact.html` (`wa.me/919876543210`) looks like a placeholder number.

## Domain and DNS

- collab-force.com is registered at **GoDaddy in Bari's account** (not Fred's), DNS `ns21/ns22.domaincontrol.com`.
  Created 2026-05-21, expires 2029-05-21. No MX records (no email on this domain).
- Switched to GitHub Pages 2026-12-09: `@` → `A` 185.199.108–111.153, `www` → `CNAME fredrc.github.io`,
  `docs/CNAME` holds the domain, HTTPS enforced. The Hostinger copy is no longer served.
