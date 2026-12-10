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

## Cleanup done 2026-12-09
Footer Blockchain/Cloud/FinTech links pointed at missing sections (repointed); logo resized
2.1 MB → 18 KB; meta description per page.

## Open content questions (need Bari/Fred — facts, not code)

- **Email addresses don't work.** The site lists info@, hello@, sales@, support@, help@ and
  business@collab-force.com, but the domain has **no MX records**, so mail to them bounces.
- **The contact form pretends to send.** `script.js` shows a success message and resets; nothing
  is delivered anywhere.
- Placeholders: WhatsApp `wa.me/919876543210`, address "123 Tech Park, Andheri West, Mumbai",
  Skype `collabforce.tech`, social icons linking to `#`.
- Claims to verify: "Founded in 2009", "500+ projects", "15+ years", "Trusted by 500+ companies",
  and client logos/names such as Bloomberg, Medtronic, Coinbase (domain registered 2026-05-21).

## Hostinger

Subscription cancelled 2026-12-09; the plan stays active until **2027-05-20**, then ends. Nothing
depends on it (DNS points to GitHub). The only copy of the old files after that date is the
local backup in `../hostinger-backups/` (not in git).
