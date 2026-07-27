# Kenny's Auto Clinic — Demo Site

Single-page demo for **Kenny's Auto Clinic LLC**, a husband-and-wife auto repair shop in
Lakeland, FL. Built demo-first for a text/call outreach pitch. `noindex` until the client
signs on.

- **Business:** Kenny's Auto Clinic LLC — auto repair
- **Address:** 1053 E Main St, Lakeland, FL 33801
- **Phone:** (863) 860-7580 → `tel:+18638607580` / `sms:+18638607580`
- **Rating:** 4.9 ★ / 129 Google reviews
- **Live URL (planned):** https://wilsonramstead.github.io/kennys-auto-clinic/

## Pitch angle

The shop parents send their college kids to. The hook: another shop told an 18-year-old
student she needed a whole new engine; her uncle sent her to Kenny's, who found the real
(small) problem. Husband-and-wife team — Kenny fixes, his wife keeps the place running.
20-year repeat customers. Friendly resident shop cats they feed out front (mentioned
tastefully). Framing is family/company/process — **no owner-shrine section**; Kenny and his
wife are each named once in the body prose, and reviews mention names naturally.

## Reviews used (real Google reviewers)

- **crexster** (5★) — 18-year-old college student told she needed an engine; Kenny found the truth.
- **Lee Turner** (5★) — honest mechanic + incredible wife who keeps it running + the property cats.
- **Zachary Lassiter** (5★) — 20+ years; "best mechanic in the state of Florida maybe the country."

## Services shown

Honest diagnostics & second opinions · radiators & cooling systems · general auto repair ·
routine maintenance · brakes & A/C (safe generics) · pre-trip & used-car checks. Nothing
invented beyond safe, universal auto-shop generics.

## Design

- **Palette — "Warm Clinic":** warm clay-rust primary `#c04a2b` (buttons/accents) · deep sage
  "care" secondary `#43705c` (labels, calm sections) · honey rating-gold `#d99a3f` (stars,
  highlights) · espresso ink `#2a211b` · warm porcelain/cream base `#f6efe4`. Unique combo vs
  the site registry.
- **Fonts:** display **Cagliostro** (brand, hero, section headings) + body **Averia Serif
  Libre** (300/400/700). Assigned/pre-verified unused pairing.

## Images (Unsplash — all HTTP 200, viewed for fit, globally unique across all demos)

- Hero / og:image / JSON-LD: `photo-1567251845299-f59a7e748228` (mechanic under a raised hood)
- Story: `photo-1677230017881-a7bd1fb08d36` (careful hands over a clean engine bay)
- Gallery — diagnostics: `photo-1684017882488-7cb7ad769fb6` (engine bay with diagnostic screen)
- Gallery — cooling: `photo-1760804462190-82832c8eb582` (radiator core behind bumper)
- Gallery — general repair: `photo-1628222274353-0f7c1adf8d21` (hands on engine internals)
- Gallery — shop cat: `photo-1773436428795-d0b451952049` (orange tabby resting between old wheels)

"Our Work" gallery is labeled as placeholder stock — swapped for the client's real photos
(shop, team, cats) after sale.

## Domain

**kennysautoclinic.com is AVAILABLE (~$11/yr).** Register at sale and point it at Pages, or
use the GitHub Pages URL for the demo pitch.

## Compliance notes

- `noindex` meta + DEMO removal comment present.
- E.164 `tel:`/`sms:` links throughout; no contact form (phone/text is the CTA).
- Absolute `og:image`; `og:url` → the planned GitHub Pages URL; `twitter:card`
  summary_large_image.
- `LocalBusiness`/`AutoRepair` JSON-LD with `aggregateRating` 4.9 / 129.
- "Website by Wilson Innovations" footer → https://wilsoninnovations.net.
- **No** fixed mobile call bar. **No** owner-shrine section. **No** invented hours, emails,
  license numbers, founding years, "licensed & insured," or 24/7 claims.
- Mobile guardrails: `overflow-x:clip`, brand-name wrap ≤560px, longhand padding on padded
  containers, `min-width:0` on grid/flex children, `overflow-wrap:break-word`.

_Do not deploy or git-commit from this build step._
