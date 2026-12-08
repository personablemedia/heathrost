# heathrost.com

Static personal site for Heath Rost. Everything is in `public/`.

## Preview locally
```bash
cd public && python3 -m http.server 8080
```
Then open http://localhost:8080.

## Deploy (Cloudflare Pages)
1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick this repo.
2. Build command: *(none)*. Build output directory: `public`.
3. Custom domains → add `heathrost.com` and `www.heathrost.com`.

After that, every push to `main` deploys.

## Still needed from Heath
- A 1–3 minute speaking reel (YouTube link).
- Confirm the book title shown in the credential strip.
- Event names/logos and organizer testimonials, if any.
