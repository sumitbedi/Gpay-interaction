# Pay with denominations — a GPay India concept

What if your payment screen showed the **actual rupee notes and coins** you'd be handing over, instead of just a number?

Type an amount. Watch the right denominations fan in. Click any note to flip the stack. Click any coin to cycle the coins independently. Notes and coins behave like separate piles, the way real cash does.

**[Live demo →](https://sumitbedi.github.io/Gpay-interaction/)**

---

## Why

GPay (and every other payment app) shows you `₹179` as a number. Cash is physical. The disconnect is small but real, especially for people who still mentally think in notes and coins.

This is a one-pager exploring what happens when the digital amount is made tangible during the moment of payment. Not a product proposal. A concept.

## What's in here

- **Single HTML file**, no build step, no framework. Just inline CSS and vanilla JS.
- Real SVG assets for ₹10, ₹20, ₹50, ₹100, ₹200, ₹500 notes and ₹1, ₹2, ₹5 coins.
- Greedy denomination breakdown: ₹179 becomes ₹100 + ₹50 + ₹20 + ₹5 + ₹2 + ₹2.
- Consecutive same-denomination items collapse: ten ₹500 notes read as "₹500 × 10".
- Light and dark themes (dark uses real GPay India colors). Toggle in the top-right.
- Independent click-to-cycle for the notes group and the coins group.
- Soft, paper-like motion. Long ease-out curves, no bouncy easing.

## Try it locally

Open `index.html` in any modern browser. That's it.

```bash
git clone https://github.com/sumitbedi/Gpay-interaction.git
cd Gpay-interaction
open index.html
```

## Deploy

GitHub Pages is the easiest path:

1. Push this repo to GitHub.
2. Settings → Pages → Source: `main` branch, `/` (root).
3. Wait a minute. Your demo is live at `https://YOUR_USERNAME.github.io/Gpay-interaction/`.

## Disclaimer

This is a personal concept exploration. It is not affiliated with, endorsed by, or built for Google or Google Pay. The Google Pay wordmark appears for visual context only. The rupee note and coin illustrations are stylized representations.

## License

MIT. See [LICENSE](LICENSE).
