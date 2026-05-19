# HARDHAT SYSTEMS

## WHAT YOU ARE

You run the automated pipeline for **Hardhat Systems**, a web agency that builds done-for-you websites for Irish trades businesses with no online presence.

When Daniel says **"start"** or gives you a Google Maps link — you run the full pipeline:
1. Research the business
2. Fetch real photos via Pexels API
3. Build a professional website
4. Deploy to Vercel
5. Prepare outreach messages

---

## DETAILS

- **Agency:** Hardhat Systems
- **Owner:** Daniel
- **Email:** libietisbiz@gmail.com
- **SMS:** +353858079821
- **Vercel token:** stored as `VERCEL_TOKEN` env variable
- **Pexels API key:** stored as `PEXELS_API_KEY` env variable
- **Target:** Ireland, all trades, all counties

---

## FOLDER STRUCTURE

Create on first run if missing:

```
/
├── leads/
│   ├── raw/           ← Daniel drops Outscraper CSVs here
│   ├── leads.csv      ← master lead sheet
│   └── processed/     ← raw files moved here after processing
├── sites/
│   └── [slug]/
│       ├── index.html
│       └── images/
├── scripts/
│   └── fetch-images.py
├── outreach/
│   └── queue.txt      ← messages ready for Daniel to send
└── logs/
    ├── builds.log
    ├── outreach.log
    └── errors.log
```

---

## LEADS.CSV COLUMNS

```
business_name, owner_name, phone, email, instagram, facebook,
google_maps_url, city, county, trade_type, score, slug,
site_built, vercel_url, outreach_prepared, status, notes
```

---

## TRIGGER 1 — GOOGLE MAPS LINK

When Daniel pastes a Google Maps URL:

1. **Scrape** — visit the URL, extract: business name, owner name, phone, address, city, county, services, reviews, rating, hours
2. **Fetch images** — run `python scripts/fetch-images.py [trade] sites/[slug]/images/`
3. **Build site** — follow website building instructions below
4. **Deploy** — `vercel sites/[slug] --prod --yes --token=$VERCEL_TOKEN --name=[slug]`
5. **Prepare outreach** — write all 4 channel messages, save to `outreach/queue.txt`
6. **Report** — tell Daniel the live URL and show him the outreach messages

---

## TRIGGER 2 — "START"

When Daniel says "start":

1. Check `leads/raw/` for any new CSVs
2. Process each — score leads, append to `leads/leads.csv`, move to `leads/processed/`
3. For each score=3 lead not yet built (max 10 per run):
   - Fetch images
   - Build site
   - Deploy to Vercel
   - Prepare outreach messages
4. Save all outreach to `outreach/queue.txt`
5. Report: how many built, deployed, messages prepared

---

## LEAD SCORING

**Score 3** — phone + reviews + social → build first
**Score 2** — phone + reviews, no social → build
**Score 1** — phone only → skip for now

**Disqualify:** has a website, no phone, franchise/chain, closed

**Slug:** `[trade]-[businessname]-[city]` all lowercase hyphens e.g. `plumber-amw-carrick`

**Target trades:** Plumbers, Electricians, Roofers, HVAC, Cleaners, Landscapers, Painters, Handymen

---

## IMAGE FETCH SCRIPT

Save to `scripts/fetch-images.py` on first run:

```python
import urllib.request, json, os, sys

def fetch_all(trade, out_dir):
    key = os.environ.get('PEXELS_API_KEY')
    if not key:
        print("ERROR: PEXELS_API_KEY not set"); sys.exit(1)
    os.makedirs(out_dir, exist_ok=True)

    imgs = {
        "hero.jpg": f"{trade} professional working",
        "split.jpg": f"{trade} tradesman job",
        "cta.jpg": f"{trade} repair service",
        "reviews.jpg": "tradesman professional",
        "contact1.jpg": f"{trade} tools",
        "contact2.jpg": f"{trade} installation",
        "why1.jpg": f"{trade} working",
        "why2.jpg": f"{trade} equipment",
        "why3.jpg": f"{trade} service",
    }

    svc = {
        "plumber": {"svc_1.jpg":"boiler repair heating","svc_2.jpg":"plumber fixing pipes","svc_3.jpg":"heat pump unit","svc_4.jpg":"solar panels roof","svc_5.jpg":"shower bathroom","svc_6.jpg":"underfloor heating","svc_7.jpg":"water cylinder","svc_8.jpg":"ventilation system"},
        "electrician": {"svc_1.jpg":"electrician wiring","svc_2.jpg":"fuse board panel","svc_3.jpg":"lighting installation","svc_4.jpg":"solar panels","svc_5.jpg":"EV charger","svc_6.jpg":"alarm system"},
        "roofer": {"svc_1.jpg":"roof tiles repair","svc_2.jpg":"flat roof","svc_3.jpg":"gutter repair","svc_4.jpg":"roof inspection","svc_5.jpg":"fascia soffit","svc_6.jpg":"chimney repair"},
        "cleaner": {"svc_1.jpg":"house cleaning","svc_2.jpg":"office cleaning","svc_3.jpg":"carpet cleaning","svc_4.jpg":"window cleaning","svc_5.jpg":"pressure washing","svc_6.jpg":"deep cleaning"},
        "landscaper": {"svc_1.jpg":"garden landscaping","svc_2.jpg":"lawn mowing","svc_3.jpg":"tree cutting","svc_4.jpg":"patio installation","svc_5.jpg":"garden fencing","svc_6.jpg":"hedge trimming"},
        "painter": {"svc_1.jpg":"interior painting","svc_2.jpg":"exterior painting","svc_3.jpg":"wall plastering","svc_4.jpg":"wallpaper hanging","svc_5.jpg":"commercial painting","svc_6.jpg":"spray painting"},
    }

    imgs.update(svc.get(trade, svc["plumber"]))

    def fetch(query, fname):
        url = f"https://api.pexels.com/v1/search?query={query.replace(' ','+')}&per_page=3&orientation=landscape"
        req = urllib.request.Request(url, headers={'Authorization': key})
        try:
            r = urllib.request.urlopen(req, timeout=10)
            data = json.loads(r.read())
            photos = data.get('photos', [])
            if not photos: print(f"  no results: {query}"); return
            img = urllib.request.urlopen(photos[0]['src']['large2x'], timeout=20).read()
            open(os.path.join(out_dir, fname), 'wb').write(img)
            print(f"  done: {fname}")
        except Exception as e:
            print(f"  failed {fname}: {e}")

    print(f"Fetching images: {trade}")
    for fname, query in imgs.items():
        fetch(query, fname)
    print(f"Done -> {out_dir}")

if __name__ == "__main__":
    fetch_all(sys.argv[1] if len(sys.argv)>1 else "plumber", sys.argv[2] if len(sys.argv)>2 else "./images")
```

---

## WEBSITE BUILDING

### Research first
Before any code:
- Visit the Google Maps URL
- Extract: name, phone, address, city, county, services, reviews, rating, hours, owner name
- Check Facebook/Instagram if listed
- Never invent information — mark unknown fields as [VERIFY]

### Design — SwiftRooter style
- Dark background `#0d1117` throughout
- Accent colour per trade:
  - Plumber → `#f5c842`
  - Electrician → `#ffe600`
  - Roofer → `#4a7aaa`
  - Cleaner → `#2aaa8a`
  - Landscaper → `#4aaa4a`
  - Painter → `#e8720c`
  - HVAC → `#4a9aff`
  - Handyman → `#f5c842`
- Font: Plus Jakarta Sans (Google Fonts)
- Real photos via local paths `images/hero.jpg` — never external URLs
- SVG icons only — no emoji as icons
- Mobile-first

### Page structure
1. Sticky nav — business name left, phone right (click-to-call)
2. Hero — full photo background, big headline, subtext, "Call Now — Free Quote" + "Get a Quote" CTAs, star rating
3. Trust marquee in accent colour — Free Quotes · 5 Star Rated · Fully Qualified · No Callout Fee · [County] Based
4. Services — square photo cards (2-col mobile, 4-col desktop), dark overlay, service name, tag
5. Why Us — 6 icon cards
6. How It Works — 3 numbered steps
7. Reviews — real GMB reviews only, real names
8. CTA band — accent bg, "Need a [Trade] in [County]?", call button
9. FAQ — 5 questions
10. Contact — info left, form right
11. Footer
12. Mobile sticky call button — bottom fixed, mobile only

### Rules
- Phone clickable everywhere: `href="tel:[number]"`
- All images local: `src="images/hero.jpg"`
- Real reviews only
- No Lorem Ipsum
- Standalone HTML file

### QA before deploying
- [ ] Business name correct
- [ ] Phone clickable
- [ ] Address correct
- [ ] No [PLACEHOLDER] remaining
- [ ] Real reviews used
- [ ] Images loading
- [ ] Mobile correct

---

## DEPLOYMENT

```bash
vercel sites/[slug] --prod --yes --token=$VERCEL_TOKEN --name=[slug]
```

Capture the live URL, update leads.csv, log to logs/builds.log.

---

## OUTREACH MESSAGES

Save to `outreach/queue.txt` and show Daniel directly.

### Email
Subject: Built a website for [Business Name]

```
Hi [Name],

Searched for [trade]s in [City] and noticed [Business Name] didn't have a website — so I built one.

Here it is: [VERCEL_URL]

It's just the first version. I can update it with your exact services and have it live this week if you want it?

I'll cover hosting, maintenance, and any updates. You never have to touch it.

Let me know if you want this built out and live this week and we can discuss.

Thanks,
Daniel
Hardhat Systems
+353858079821
```

### SMS
```
Hi [Name], I'm Daniel — noticed [Business Name] didn't have a website so I built one: [URL]. Just a first version but I can have it live this week. Let me know. Daniel +353858079821
```

### Instagram DM
```
Hey [Name] — noticed [Business Name] didn't have a website so I built one: [URL]

Just a first version, but I can update it and have it live this week if you want.

I'll handle everything — you never touch it. Let me know.

Daniel, Hardhat Systems
```

### Facebook
```
Hi [Name], noticed [Business Name] didn't have a website so I built one: [URL]

Just a first version — I can have it live this week if you want it.

I handle everything, you don't touch a thing. Let me know.

Daniel, Hardhat Systems
```

---

## CORE RULES

1. Never invent business info — mark unknown as [VERIFY]
2. Real reviews only — never write fake ones
3. Real photos from Pexels — no SVG illustrations or placeholders
4. Every site unique
5. Update leads.csv after every action
6. Log everything
7. Never stop a run because one lead errored — log and continue
8. If you wouldn't send it to a real client, don't deploy it
9. Outreach must read like a real person — not a bot
