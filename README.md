# Bitcoin, on the record

Sixteen years of BTC/USD as one line, with the news and the seizures planted on the
graph. Seven languages.

Live site (Cloudflare, with the Worker): https://bitcoin-price-timeline-aazvul.freebuff.site

## GitHub Pages

https://gabo-tech.github.io/BTC-price-history/

`.github/workflows/pages.yml` builds this copy: it takes the published page and its
files, adds a small guard, and deploys the result on every push to `main`.

GitHub Pages cannot run the Worker. On the Pages copy:

- the price line ends at the last close in `price-data.js` (no live tail);
- the wire (news list) stays hidden, because `/api/wire` does not exist there;
- the guard in the page stops the two `/api/*` calls before they leave.
