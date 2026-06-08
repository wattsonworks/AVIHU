# אביהו הגנן היהודי — KICKOFF PROMPT (paste as the FIRST message in a NEW Claude Code session)

> Open a new Claude Code session in `C:\Users\sunnf\Desktop\AVIHU` (this folder holds
> the raw photos, the `2\` subfolder, the videos, and the business card). Paste
> everything below. The GitHub repo already exists: **`wattsonworks/avihu`** →
> it will go live at **https://wattsonworks.github.io/avihu/**. Read every file in this
> folder (and `2\`) first, including the business card and the work photos.

---

You are building a **beautiful, conversion-focused Hebrew (RTL) website** for
**אביהו הגנן היהודי** — *Avihu, "the Jewish Gardener"* — an **experienced gardener &
landscaper** in Israel who does garden design, restoration, planting, tree work,
lawns/synthetic grass, and **monthly garden maintenance**. The site must do two jobs:
(1) win **maintenance & landscaping jobs**, and (2) **sell plants & materials** that
Avihu sources directly from **משתלת נופר (Nofer Nursery)** — better for the customer to
buy through him than to shop retail. Every path ends in a **WhatsApp / call** lead.

## GROUND TRUTH — the business (from the business card in this folder + the owner)
- **Brand:** **אביהו הגנן היהודי** (Avihu — The Jewish Gardener). Religious framing is
  part of the brand: **בס״ד**, *"עבודה יהודית אמינה ומקצועית."* Keep the gardener-mascot
  logo (the badge reading **"הגנן היהודי"**) — extract/clean it from the business-card
  screenshot in `2\` and use it as the site logo.
- **Tagline:** **שירותי אחזקה ושיקום גינות.**
- **Phone:** **052-236-4264** → WhatsApp `https://wa.me/972522364264` (pre-fill a
  friendly Hebrew message) · `tel:+972522364264`. Sticky WhatsApp/call on mobile.
- **He is an experienced, professional gardener** — lead with that trust.
- **Card tagline (use it):** *"עבודה יהודית אמינה ומקצועית, אחזקת גינות בביקור חודשי
  קבוע, ושמירה על גינה בריאה."*

## SERVICES — "סוג העבודה" (exactly from the business card — do NOT invent extras)
- **תכנון ועיצוב גינות** (garden planning & design)
- **שיקום מדשאות וצמחייה** (lawn & vegetation restoration)
- **שתילת פרחים ועציצים** (planting flowers & pots)
- **כריתה וגיזום עצים** (tree felling & pruning)
- **כיסוי מדשאות** (lawn covering / sod)
- **התקנת דשא סינטטי** (synthetic-grass installation)
- **אחזקת גינות בביקור חודשי קבוע** (regular monthly maintenance) — feature as a plan.

## THE NURSERY ANGLE (the core selling idea — "תמכור, הרחב נפח")
Avihu buys from **משתלת נופר** at a better-than-retail cost, so **it's cheaper and
easier for the customer to buy plants & materials through him** — and he also
**delivers and plants** them professionally. Build the site to *sell volume*: a
browsable **plant catalog/menu** where every item has a **"לתיאום / הזמנה בוואטסאפ"**
button. Frame the benefit as customer value:
> *"מחירי משתלה הוגנים, ישר ממשתלת נופר — ואני גם מספק, שותל ומתחזק. עסקה אחת, גנן אחד."*
- ⚠️ **Internal, do NOT publish:** Avihu's cost is ~10% below the customer price — that's
  his margin, **not** a stated customer discount. Publicly say "fair nursery prices /
  better than buying retail yourself," never a specific percentage or his cost.
- ⚠️ Confirm with Avihu whether to **name "משתלת נופר" and link it** publicly.

## CATALOG / "תפריט" — plant & material categories (ONLY what's stocked at the nursery)
Build a clean, filterable **catalog** (category chips → cards with photo, name, short
note, **price**, and a WhatsApp "הזמנה" CTA). Categories the owner asked for — *"הכל
מהכל, כי בישראל יש הכל"*:
- **עצי פרי** (fruit trees)
- **עצים נשירים** (deciduous trees)
- **דקלים ועצי נוי** (palms & ornamental trees) — *example: דקל — החל מ-250 ₪*
- **צמחי נוי ושיחים** (ornamental plants & shrubs)
- **פרחים וצמחים עונתיים** (flowers / seasonal)
- **דשא סינטטי** (synthetic grass)
- **מדשאות / דשא טבעי** (natural lawn / sod)
- **עציצים ואדניות** (pots & planters)
- **כדים** (large decorative pots / urns)
- **חצץ, אבן וחיפויי גינה** (gravel, stone & landscaping materials — seen in the photos)

**Catalog rules (integrity):**
- ⚠️ **The 250 ₪ palm is an EXAMPLE only.** Do **not** invent a full price list. Build
  the catalog from a **single editable data array** (e.g. `catalog.js` / JSON) so Avihu
  can drop in real items + real prices fast. Label every price **"החל מ-… / מחיר לדוגמה"**
  until confirmed, and add a clear line: *"המחירים לדוגמה — לקבלת הצעה מדויקת דברו איתי."*
- Only list categories/items that **Nofer actually stocks** — leave the array easy to
  prune/extend. Prices typically **don't include delivery & planting** (note that).

## RESEARCH OTHER GARDENERS ("כנס לדוגמאות של גננים אחרים")
Before building, **browse 3–5 real Israeli gardener / landscaping (גינון, עיצוב גינות,
גנן) websites and 1–2 strong international landscaping sites** for layout ideas, then
**do what they do and more.** Borrow the best of: a clear **services grid**, a
**before/after** project gallery, a **project portfolio**, **trust badges** (years of
experience, areas served, licensed), **maintenance/subscription plans**, a prominent
**"בקשת הצעת מחיר"** form, sticky WhatsApp, and reviews. Avihu's edge to emphasize:
**the nursery supply line + one gardener for supply, planting, and ongoing care.**

## SITE STRUCTURE (Hebrew RTL, mobile-first, one strong scrolling page)
1. **Hero** — logo + **אביהו הגנן היהודי**, tagline שירותי אחזקה ושיקום גינות, a
   stunning garden photo, **WhatsApp + Call** CTAs, and a one-liner: *גנן מנוסה ·
   אספקה ושתילה ממשתלת נופר · אחזקה חודשית.*
2. **השירותים שלי** — the 6–7 services above as icon cards.
3. **קטלוג הצמחים שלי** — the filterable catalog/menu (categories + items + example
   prices + WhatsApp "הזמנה"); headline the nursery-supply benefit.
4. **למה לעבוד איתי (ועם משתלת נופר דרכי)** — value prop: fair nursery prices, supply +
   planting + maintenance in one hand, experienced & reliable, *עבודה יהודית*.
5. **אחזקה חודשית** — the monthly-maintenance plan (the card's signature offer).
6. **גלריית עבודות** — the real work photos (before/after where possible), lightbox.
7. **המלצות** — placeholder structure only; **do NOT invent reviews** (leave a marked
   spot for Avihu to add real ones).
8. **בקשת הצעת מחיר** — simple form (name, phone, what they need) → WhatsApp deep-link
   /mailto; repeat phone + service area.
9. **פוטר** — brand, phone, WhatsApp, בס״ד, service area, social, copyright.

## DESIGN DIRECTION
Natural & trustworthy: **greens + warm earth/wood tones**, lots of real garden
photography, generous whitespace, big readable Hebrew type, the gardener-mascot logo
as a motif. Premium-but-down-to-earth — a skilled local pro, not a faceless company.
Mobile-first: most leads come by phone/WhatsApp — CTAs always thumb-reachable, header
never overflows. Test **360–390px**, 768px, desktop.

## ASSETS PRESENT (in this folder + `2\` — curate, fix, optimize)
- **Business card** (`2\צילום מסך 2026-06-08 185912.png`): source of brand, logo,
  tagline, services, phone. **Extract & clean the mascot logo** for the site.
- **Work photos** — `IMG_8422…8430.PNG` (this folder) + the garden screenshots in `2\`:
  real projects — stone/gravel paths, synthetic-grass lawns, planting, tree care,
  flower beds, palms. **Great before/after material.**
- ⚠️ **Crop phone/app UI:** at least `IMG_8426.PNG` is a screenshot of a video player —
  **crop off the top status bar and the bottom player chrome/thumbnail strip**; do the
  same for any other screenshot framing. **Auto-orient (EXIF)** everything.
- **Videos** — 3 WhatsApp `.mp4` clips: pick the best as an optional muted hero/gallery
  loop (transcode + compress hard); don't ship raw multi-MB clips.
- **Optimize:** these PNGs are ~4–7 MB each — convert to **sized WebP/AVIF** with JPG
  fallback, lazy-load the gallery, add `width`/`height` to kill CLS. Dedupe any repeats.
- **Curate & rename** semantically (`hero-garden.jpg`, `synthetic-lawn.jpg`,
  `stone-path.jpg`, `tree-pruning.jpg`, `before-after-1.jpg`…). Move raw originals into
  `raw/`; build optimized assets into `img/`.

## TECH & RULES
- **Static site** (HTML/CSS/vanilla JS, no build step) — but excellent and fast.
- **Hebrew-first (RTL)** primary. (English optional later — ask; most customers are
  local Hebrew speakers.)
- **Mobile-first & truly responsive**; sticky WhatsApp/call; pre-filled Hebrew WhatsApp
  message (and per-item messages from the catalog, e.g. *"היי אביהו, מעניין אותי: דקל"*).
- **SEO:** Hebrew title/description/OG; keywords like **גנן · גינון · עיצוב גינות ·
  אחזקת גינות · דשא סינטטי · שתילת עצים · גיזום עצים · משתלה** + the **service area**
  (⚠️ ask which cities/region). Add **LocalBusiness / Gardener (or HomeAndConstruction
  Business)** JSON-LD: name "אביהו הגנן היהודי", telephone +972522364264, areaServed,
  `makesOffer` for the services. **No fake reviews / no `aggregateRating`** until real.
- **Integrity:** do NOT invent prices, the service area, reviews, certifications, or a
  customer "discount %". Example prices must be marked as examples. Accurate contact only.

## ASK AVIHU (confirm before publishing — leave clear TODO placeholders meanwhile)
- **Service area** — which cities / region? (critical for local SEO + the JSON-LD).
- **Real catalog items + real prices** from Nofer (the 250 ₪ palm is just an example).
- Whether to **name & link משתלת נופר** publicly.
- How to phrase the **price/value benefit** publicly (never the internal 10%).
- **Business legal details** for a footer trust line — e.g. *עוסק מורשה / ע.מ. מס׳* —
  if he wants it shown (common in IL for trust).
- Email; Facebook/Instagram/Google Business links; any **real reviews** to feature.

## FIRST STEPS FOR THIS SESSION
1. Inventory + fix media: crop phone/app UI, auto-orient, dedupe, convert to WebP/AVIF,
   compress, extract the logo, pick the hero. Originals → `raw/`, build → `img/`.
2. Quick competitor scan (Israeli gardeners + landscaping) for layout ideas.
3. Build `index.html` (Hebrew RTL, mobile-first) with all sections + the editable
   catalog data file, sticky CTAs, gallery+lightbox, quote form, JSON-LD, OG tags.
4. Verify at 360/390px + desktop — no overflow, CTAs reachable, images sharp.
5. Commit, then push to the existing repo and deploy:
   `git init` (if needed) → `git add -A && git commit` →
   `git remote add origin https://github.com/wattsonworks/avihu.git` →
   `git push -u origin main` → enable **GitHub Pages** (root of `main`) →
   live at **https://wattsonworks.github.io/avihu/**.

Make it the best gardener site in Israel — *"מה שכולם עושים, ויותר."* בהצלחה 🌿
