# JoySnapPrint – Netlify-ready site

A clean, responsive, single-page site with Netlify Forms for orders.

## Quick Deploy
1. Download the ZIP in this chat and extract it.
2. Push to a new GitHub repo **or** drag-drop the folder into Netlify's **"Sites" → "Deploy site"**.
3. In Netlify → **Forms**, you should see a form called `jsp-order` after the first submission.
4. (Optional) Enable reCAPTCHA v2 checkbox in **Site settings → Forms → reCAPTCHA**.

## Customization
- Edit `index.html` text, pricing, and sections.
- Replace placeholder images in `/assets` with your real photos.
- Colors are set in `/css/styles.css` as CSS variables.

## Stripe Checkout (optional, no backend)
- Create Product links in Stripe.
- Add buttons like `<a class="btn" href="https://checkout.stripe.com/pay/...">Buy now</a>` where you want instant checkout.
- Or use Netlify Functions later for a full cart.

## Local dev
You can serve locally with any static server:
```bash
python3 -m http.server 3000
# then visit http://localhost:3000
```