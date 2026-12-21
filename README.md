# Swiggy Campus Mode: Batch. Shield. Scenes.

Clickable prototype for **Swiggy Food for Thought 2.0**.
**Team 83** · BIT Mesra, Ranchi · Aditi Singh & Vaibhavi Sinha

One file (`index.html`), no build step, no dependencies. All data is sample data.

## What it shows

| Screen | What to look at |
| --- | --- |
| SquadDrop lobby | Hostel-gate drop windows (lunch, dinner, exam night), a 4/5 group meter, and a Join drop button. Joining unlocks ₹0 fees and farther restaurants. |
| Checkout | The Same Delivery shelf: up to 2 Instamart items in the same bag at ₹0 extra fee. Bill shows fees waived. |
| Tracking | Live order stages, the FreshShield pre-dispatch check, and a collapsible Scenes card with event passes. |
| Proof-snap refund | Photo in, instant `SORRY49` credit out. The photo is SHA-256 hashed so the same picture cannot be reused, and refunds are capped at 2 a month. |
| Campus Flex Pass | ₹49 a month. Toggle it to see the bill and Scenes change. |

The right-hand panel has a walkthrough, a **60-second demo** button (use it while screen-recording), a unit-economics calculator, and a log of the Swiggy MCP calls each screen makes.

## Run it locally

Open `index.html` in any browser. Or:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy

**Swiggy's rules:** prototypes and materials must not be published or shown on a public platform without Swiggy's approval. Use a **private** repo and an unlisted video link.

- **GitHub Pages:** push to `main`, then Settings → Pages → Source: GitHub Actions. The included workflow in `.github/workflows/pages.yml` deploys the site. Pages from a private repo needs a paid GitHub plan; on a free plan, use a local run or a private deploy below.
- **Vercel or Netlify:** import the repo, or drag the folder in. Framework preset: Other. Build command: none. Output directory: `.`. Turn on password or team-only protection.

## Wire in the real Swiggy MCP

The adapter is the `MCP` object near the top of the script. By default it runs in **mock mode**. To go live, add this before the main `<script>`:

```html
<script>
  window.SWIGGY_MCP_URL = "https://your-proxy.example.com/mcp";   // JSON-RPC endpoint
  window.SWIGGY_MCP_HEADERS = { Authorization: "Bearer <token>" }; // if required
</script>
```

Then rename the tool names in `KIND` and `MOCK` to the real ones from Swiggy's MCP documentation. Live calls fall back to sample data if a request fails. Do not put a real token in a public repo, and call MCP through a small server-side proxy if the endpoint blocks browser requests (CORS).

Tool names marked `proposed` in the log (`campus.join_batch`, `freshshield.*`, `scenes.list_events`) are the new Campus Mode services the business case asks Swiggy to build. They stay simulated.

## Unit-economics model

`cost per order = ₹7.5 + ₹47.5 ÷ orders in batch`

This fits the two figures in the business case: ₹55 for a solo order and ₹17 for a 5-order batch (-69%). Add-on revenue per order = ₹60 × attach rate (8% in the base case).

## 3-minute video outline

1. The problem and the 4/5 gate (15 s). 2. Join drop and the fees unlock (20 s). 3. Checkout shelf (25 s). 4. Tracking, FreshShield and Scenes (30 s). 5. Proof-snap refund and the duplicate block (30 s). 6. Unit economics slider and the MCP log (40 s). 7. Close on the North Star metric (20 s).
