# Triskele swirl dish

A slab-built ceramic dish: one clay disc cut into a round base and three spiral petals. Each petal laps onto the base and onto its neighbour, which cups the form into a shallow bowl, and the cut edges become the swirling rims.

This repo has a printable template generator and a 3D preview of the fired piece.

## What's here

| Path | What it is |
| --- | --- |
| `public/index.html` | Template generator. Set the size and shape, then print a full-scale cutting pattern, tiled across Letter or A4 sheets. |
| `public/preview-3d/index.html` | Interactive 3D model of the finished dish (three.js), built from the same geometry. |
| `public/templates/` | Ready-to-print PDFs (6" and 8" outer circle). |

Both pages are single self-contained HTML files. Open them in a browser; no build step. The 3D preview loads three.js 0.160.0 from jsDelivr.

## Deploying to Cloudflare

The site is a Cloudflare Workers static-assets project: `wrangler.jsonc` points at `public/`, and there's no Worker script or build step. Everything in `public/` is published, nothing outside it is.

From your machine:

```bash
npm install
npx wrangler login
npm run deploy
```

That publishes to `triskele-swirl-dish.<your-subdomain>.workers.dev`. `npm run dev` serves the same thing locally on port 8787.

Or connect the repo in the Cloudflare dashboard (Workers & Pages → Create → Import a repository). Leave the build command empty and keep the deploy command as `npx wrangler deploy`; every push to the production branch then redeploys.

`public/_headers` sets response headers and `public/404.html` is the not-found page. To use your own domain, add it under the Worker's Settings → Domains & Routes.

## Template controls

- **Outer circle diameter.** The wet slab size, 4" to 20". You can type an exact value or use the slider.
- **Number of lobes.** 2 to 6.
- **Overlap per dart.** How far each petal laps onto its neighbour. More overlap gives a deeper bowl.
- **Slit sweep.** How far each cut curls around before it meets the base.
- **Centre base radius.** The size of the cut-out base the petals attach to.
- **Red dot positions.** Move the matching A/B/C dots along the outer circle and around the base. Each letter on the outer circle attaches at the same letter on the base.
- **Clay shrinkage.** Used for the fired-size estimate.

## Reading the template

- **Solid lines.** Cut. This includes the outer circle, the base circle and the spiral slits.
- **Hatched band.** Petal edge. Score the underside.
- **Blue band.** Landing zone. Score the top. The flap's cut edge sits on the dashed line.
- **Red A/B/C.** Each outer-circle letter attaches to the same letter on the base.
- **1" square.** Check it measures 1" before cutting. Print at 100% / Actual size.

## Building it

1. Roll a slab about 1/4" (6 mm) thick and compress both sides. Let it stiffen to soft leather-hard.
2. Cut every solid line, so you have one base and three petals.
3. Trace the dashed lines through the paper with a needle tool.
4. Set the base in a shallow form. Score and slip its blue ring and the hatched inner edge of each petal. Line up A/B/C first, then lap each petal onto the ring.
5. Overlap each petal onto its neighbour's blue zone until the cut edge sits on the dashed line.
6. Compress every seam from the underside, then lift and round the cut edges into rims.
7. Dry slowly under plastic. The ring joint around the base is where cracks start.
