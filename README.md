# Dodo Cosmetics shop

Single-file static shop (`index.html`) for GitHub Pages.

## Edit products
Open `index.html` and edit the `PRODUCTS` list near the bottom: names, descriptions, prices (`price`) and stock (`stock`, 0 = sold out).

## Connect payment and emails (both currently in demo mode)
Settings are in the `CONFIG` block in `index.html`:
- `PAYMENT_URL`: payment link/page from your provider (Bit / cards). Set the provider's success URL to `https://YOUR-SITE/?paid=1`.
- `EMAILJS`: your EmailJS keys, so the customer and you get the order confirmation email.
- `OWNER_EMAIL`: where your copy of each order goes.
