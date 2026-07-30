# DEPLOY.md — Get it live and taking crypto (step by step)

Total cost: **$0**. Total time: about **1 hour**. No company or bank needed.

> ⚠️ **Verify as you go:** payment platforms change their country rules often.
> If one won't let you sign up from Lebanon, try the next option listed — don't
> get stuck. All of them pay out in crypto, which is what matters for you.

---

## Part 1 — Put the store online (free, 10 min)

Your store is a single self-contained file: `store/index.html`. No build step.

**Easiest option — Netlify Drop:**
1. Go to `https://app.netlify.com/drop`
2. Drag the whole `store` folder onto the page.
3. You instantly get a live URL like `your-store.netlify.app`. Done.

**Better option — Cloudflare Pages** (free, faster, custom domain later):
1. Make a free GitHub account, upload the `30k` folder to a repo.
2. Cloudflare Pages → "Connect to Git" → pick the repo → set the folder to `store`.
3. Deploy. Free HTTPS URL.

A custom domain (like `foundry.store`) costs ~$10/yr — optional, do it once you
have your first sale. Not needed to start.

---

## Part 2 — Set up crypto checkout + auto-delivery (30 min)

You need something that (a) takes crypto and (b) delivers the file automatically.
As of 2026, **Sellix is shut down** — do not use it. Current options:

### Option A (recommended) — Billgang  `billgang.com`
Purpose-built for selling digital products with crypto + automatic delivery +
fraud protection. Absorbed most former Sellix sellers.
1. Sign up. Verify email.
2. Create a **product** → upload `products/launch-kit` as a **.zip**
   (zip the folder so buyers get all 4 templates + LICENSE + preview page).
3. Set price **$15**, currency USD.
4. Enable **crypto payments** (USDT/BTC/ETH) in payment settings.
5. Add your **USDT wallet address** for payouts (see Part 3 for getting a wallet).
6. Copy the product's **checkout link**.

### Option B — NOWPayments `nowpayments.io` or Cryptomus `cryptomus.com`
Pure crypto gateways (non-custodial, low fees ~0.5%). Great for crypto payment,
but delivery isn't automatic — you'd send the file link on your success page.
Use this if Billgang won't accept you. Create a **payment link / invoice** for
$15 and use that as your Buy link. Then host the zip behind the success page.

### Connect the button to your store
Open `store/index.html`, find this line (there's one placeholder):
```html
<a class="btn btn-primary" href="SELLIX_URL_KIT" target="_blank" ...>Buy with crypto →</a>
```
Replace `SELLIX_URL_KIT` with your real checkout link from Billgang/NOWPayments.
Re-deploy (drag to Netlify again, or push to GitHub). Done.

> The variable is still named `SELLIX_URL_KIT` in the file just as a searchable
> placeholder — it works with any provider's link.

---

## Part 3 — Get a crypto wallet + cash out to Lebanon

### Get a wallet (free, 5 min)
- Install **Trust Wallet** or **MetaMask** (for USDT, use the **TRC-20 / Tron**
  network — lowest fees). This gives you a wallet address to receive USDT.
- Or receive straight into a **Binance** account if you have one.

### Turn USDT into cash / Whish (this is the part that works in Lebanon)
Once USDT is in your wallet, convert it locally:
- **Binance P2P** — sell USDT to local buyers, get paid to Whish / cash. Most liquid.
- **Local OTC services** — `USDTLEB`, `Sinbad`, and `Pursa` buy/sell USDT in
  Lebanon and can pay out to **Whish Money** or cash pickup. Verify current rates
  and fees before each use.
- **Spend it directly** — a growing number of Beirut merchants accept USDT.

This closes the loop: buyer pays you crypto → you convert to Whish/cash. This is
exactly the payment path that PayPal/cards blocked for you before.

---

## Part 4 — Test before you promote

1. Open your live store URL on your phone.
2. Click **Buy with crypto** → confirm the checkout page loads and shows $15.
3. Do one **real tiny test purchase** yourself (or a friend) to confirm the file
   delivers and the USDT arrives. Never sell something you haven't tested.

---

## Quick reference — what's in this folder

```
30k/
├─ store/
│  └─ index.html          ← your storefront (deploy this)
├─ products/
│  └─ launch-kit/         ← ZIP this folder = the product you sell
│     ├─ index.html       ← preview/"start here" page for buyers
│     ├─ LICENSE.txt
│     └─ templates/       ← the 4 landing pages
├─ docs/
│  ├─ PLAYBOOK.md         ← how to actually make money (read this)
│  └─ DEPLOY.md           ← this file
└─ README.md
```

That's the whole system. Now go do Part 1.
