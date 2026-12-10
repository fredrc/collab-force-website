# AGENTS.md — collab-force.com website

**Owns:** the CollabForce public website, hosted on GitHub Pages from `docs/` on `main`.

Moved from Hostinger on 2026-12-09. It was already plain HTML/CSS/JS, so `docs/` is the
Hostinger `public_html` as-is (minus `README.md`, which is now this repo's root README).
Local backup: `../hostinger-backups/collab-force.com.zip` (not in git).

- The contact form (`contact.html`) has never sent anything — on Hostinger either (the site was
  only static files, no server code or form service). See the open questions below for details.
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
- **The contact form has never worked.** `script.js` attaches its handler to `.contact-form form`,
  but the form is `<form class="enhanced-contact-form" id="contactForm">`, so the handler never runs.
  The browser then submits by GET to `contact.html` itself: the page reloads, the form clears, and
  every field (name, email, phone, message…) lands in the URL. Nothing is delivered. Fixing it
  needs a form service (e.g. Formspree) plus correcting that selector.
- Placeholders: WhatsApp `wa.me/919876543210`, address "123 Tech Park, Andheri West, Mumbai",
  Skype `collabforce.tech`, social icons linking to `#`.
- Marketing claims ("Founded in 2009", "500+ projects", client logos such as Bloomberg, Medtronic,
  Coinbase) are the owners' to judge. The company predates its 2026 domain; some template
  exaggeration is expected. Not ours to edit.

## Ownership

CollabForce is run by Bari and a business partner in India. Fred hosts the site but does not work
on its content (2026-12-09). Content changes come from them; keep technical fixes minimal.
