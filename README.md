# Opportunity Radar

One personalised radar of student opportunities — internships, hackathons, competitions,
scholarships, fellowships, workshops, research placements and volunteering — ranked against
a student's degree, year of study, skills, interests and location.

**Live prototype:** https://claude.ai/code/artifact/a4486a70-4c36-435c-909d-16dd2a5991bc

---

## Run it

There is no build step, no npm install, no framework. `index.html` is the entire application.

```bash
# just open it
start index.html            # Windows
open index.html             # macOS

# or serve it (needed if you later add fetch() calls to real APIs)
npx serve .
python -m http.server 8000
```

Everything runs in the browser. Profile and saved opportunities live in `localStorage`,
so there is no backend, no account and no data leaving the device.

---

## Deploy it

Any static host works. Pick one:

| Host | How | Notes |
|---|---|---|
| **GitHub Pages** | Push this folder to a repo → Settings → Pages → Deploy from branch, `/root` | Best if you want others to contribute via pull requests |
| **Netlify Drop** | Drag the folder onto https://app.netlify.com/drop | Live in ~10 seconds, no account needed to try |
| **Vercel** | `vercel deploy --temporary` (no account) or `vercel --prod` once logged in | Zero-config: no `vercel.json`, no build command, no output directory. Adding a `vercel.json` with `cleanUrls` made the root path 404 — leave it out |
| **Cloudflare Pages** | Connect the repo, leave build command empty, output dir `/` | Free custom domains |

GitHub Pages, start to finish:

```bash
git init
git add .
git commit -m "Opportunity Radar prototype"
git branch -M main
git remote add origin https://github.com/<you>/opportunity-radar.git
git push -u origin main
# then: repo Settings -> Pages -> Source: main / (root)
```

The site lands at `https://<you>.github.io/opportunity-radar/`.

---

## Where things are

All line numbers refer to `index.html`.

| What | Line | Notes |
|---|---|---|
| Taxonomies — fields, types, skills, cities, disciplines | 478–494 | Add a field here and it appears in onboarding *and* the filter bar automatically |
| `LEARN` — skill → what to do about it | 496 | One sentence of concrete advice per skill; shown in gap analysis and on the dashboard |
| `SAMPLE` — the 35 curated listings | 527, continued at 624 | See the record shape below |
| `SOURCES` — the source registry | 791 | The extension point for real feeds |
| `normalise()` — canonical record shape | 808 | Every adapter must output this |
| `evaluate()` — the matching engine | 845 | Weights, caps and explanation generation |
| `card()` — the opportunity card | 1054 | Match ring, badges, why-block, gap-block, apply button |
| `passes()` — filter logic | 1099 | |
| `renderDash()` — dashboard | 1167 | Stat tiles, deadlines, skill gaps, recommendations |

---

## Adding opportunities

Append to `SAMPLE`. `dueIn` and `addedAgo` are **day offsets from page load**, not fixed
dates — that keeps a demo from going stale. Real sources should set a real `deadline`
instead (see the adapter section).

```js
{
  id:"unique-slug",
  title:"Programme name",
  org:"Organisation",
  type:"Internship",                       // one of TYPES
  fields:["AI & Data","Social Impact"],    // from FIELDS
  loc:"Bengaluru, India",                  // human-readable
  cities:["Bengaluru"],                    // from CITIES, for filtering; [] if remote/abroad
  remote:0, abroad:0, paid:1,
  stipend:"₹20,000",
  dueIn:19, addedAgo:3,                    // days from now
  years:[1,2,3],                           // eligible years of study, 5 = postgraduate
  disc:null,                               // null = any discipline, else array from DISCIPLINES
  need:["Research Writing"],               // hard requirements — missing ones become gaps
  nice:["Statistics"],                     // helpful but optional
  beginner:1,
  elig:"One sentence of eligibility, as the source states it.",
  desc:"One sentence on what it actually is.",
  url:"https://official-page",             // the Apply button target
  src:"Programme site"
}
```

Two rules the prototype follows deliberately, and any contribution should too:

1. **`url` points at the official page.** Never an aggregator, never a referral link.
2. **Deadlines are marked illustrative in the UI.** If you wire a real source, drop the
   notice banner (`NOTICE`) for records that carry a verified date.

---

## Adding a real source

This is the part the prototype was structured for. No scraping — permitted APIs,
authorised partner feeds, or an import your own college maintains.

Nothing in the ranking, filtering or dashboard code knows where a record came from. It only
sees the canonical shape. So a new source is one object:

```js
SOURCES.push({
  id:   "kaggle",
  name: "Kaggle Competitions",
  kind: "Public REST API",
  live: true,
  fetch: async () => {
    const raw = await fetch(ENDPOINT, { headers:{ Authorization: TOKEN } })
                        .then(r => r.json());
    return raw.items.map(toRecord);   // map their shape into ours
  }
});
```

Then load from every live source instead of just the first:

```js
// currently, in init():
OPPS = await SOURCES[0].fetch();

// multi-source:
const batches = await Promise.all(SOURCES.filter(s => s.live).map(s => s.fetch()));
OPPS = dedupe(batches.flat());
```

Fields may be missing and the app degrades gracefully — a listing with no skills data simply
scores on field, eligibility and location instead.

**A note on sourcing.** Six sources are registered, one live. The five marked *Ready to
connect* are placeholders describing what each integration needs (an API token, a data-use
agreement, a CSV endpoint). Do the paperwork before flipping `live: true` — the point of the
architecture is that the legal step, not the code, is the gate.

---

## How the ranking works

`evaluate(opportunity, profile)` returns a score, an explanation, and a gap list. It is a
transparent weighted function, not a model call — every point maps to a reason the student
can read back.

| Signal | Max | |
|---|---|---|
| Field / interest overlap | 30 | 2+ matching fields = full marks |
| Required skills held | 14 | proportional to how many of `need` you have |
| Nice-to-have skills held | 12 | 5 each, capped |
| Year of study eligible | 14 | |
| Discipline fit | 12 | 8 if the listing is open to any discipline |
| Location / remote / abroad fit | 14 | |
| Preferred opportunity type | 10 | |
| Beginner fit | 8 | first/second years get the bonus on beginner-friendly listings |
| Funded | 4 | |
| Deadline runway | 4 | penalises listings closing in days |

Normalised over `MAX_SCORE` (122), then capped: **46%** if the student's year is outside the
eligibility window, **62%** on a discipline mismatch. Those listings stay visible on purpose —
a first-year seeing a third-year fellowship at 40% with *"you become eligible in 2 years"*
is the whole point of the product.

**To retune:** change the constants in `evaluate()` and `MAX_SCORE` together. To swap in a
real LLM ranker, keep `evaluate()` as the offline fallback and have the model return the same
`{score, why, missingSkills, strengthen, eligIssues, eligible}` object — the UI needs nothing else.

---

## Known limitations

- **Ranking is deterministic, not an LLM.** Explainable and works offline, but it cannot read
  a listing's prose the way a model could. Best next upgrade.
- **State is per-browser.** `localStorage` only. No accounts, no sync across devices, no
  sharing a saved list with a friend. A backend would be the second upgrade.
- **No deadline reminders.** The dashboard shows what is closing; it cannot email or notify.
- **Sample deadlines.** Real programmes, illustrative dates. Flagged in the UI.
- **Single file.** Fine at this size; split into modules if it grows past this.

---

## Suggested roadmap

1. LLM-assisted ranking, with `evaluate()` kept as the fallback.
2. Accounts + a hosted profile so saved lists follow the student.
3. Two real source integrations, chosen for having clean permitted APIs.
4. Deadline reminders (email or push).
5. A college-admin view so a placement cell can push verified local opportunities.

---

Built as a prototype. Sample data is curated by hand; nothing is scraped.
