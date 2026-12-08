# heathrost.com

Heath Rost's personal brand site: a small, simple speaker site with photos and video of Heath speaking. Style reference: Marcus Sheridan's site (simple, big stage photos, video, one clear "Book Heath" call to action).

## Layout
- `public/` is the whole site, served as-is by Cloudflare Pages (no build step).
- `public/index.html` holds the page, with its CSS inline. `public/img/` holds the photos and `public/fonts/` holds Inter.
- Brand: navy #0b1622, gold #e2a84f / #c98a2e, font Inter.

## Rules the owner has set
- **Photos:** a person in a photo faces the camera or toward the text beside it, never away. Never crop off a person's head, hair, arms or hands: show the full photo and adjust the layout instead. The gallery uses natural aspect ratios for this reason.
- **No made-up proof:** never invent event names, logos, testimonials, numbers or book titles. Use only what the owner has provided.
- **Secrets:** never ask for keys or passwords in chat. They go in Cloudflare secrets.
- **Deploy:** push to `main`; Cloudflare Pages auto-deploys once the Pages project is connected to this repo.
- **Changes:** keep a short entry at the top of `CHANGES.md` for each deployed change: date, commit, what changed, how to undo it (`git revert <commit>`).
- Before pushing a visual change, check it at desktop (1440px) and phone (390px) widths with no horizontal scroll.

## Related
- The EPLP site (estateplanningleadpros.com) is a separate repo: personablemedia/eplp. Photos here were copied from its `generator/static/img/`.
