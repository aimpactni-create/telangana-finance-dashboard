# Updating the Telangana Finance Dashboard

The page reads its numbers from two JSON files and keeps a copy of both inside `index.html` for offline use.

| File | Purpose |
|---|---|
| `data/telangana.json` | All figures, the verdict, comparison table, share cards and "what this means" lines |
| `data/updates.json` | The "Numbers last checked" date and the Latest Updates list |
| `index.html` | Layout and code, plus inline fallback copies (`#fallbackTelangana`, `#fallbackUpdates`) |

The page fetches both files at load with `?t=<timestamp>` so browsers and GitHub Pages do not serve a stale copy. If the fetch fails (for example when opened from `file://`), it uses the inline copies. The **Check for latest numbers** button fetches both files again, re-renders the page, and shows either "Updated just now" or "Already up to date — next official release: …".

## Schema: `data/telangana.json`

```json
{
  "meta": {
    "lastUpdated": "YYYY-MM-DD",
    "lastUpdatedDisplay": "1 January 2027",
    "nextRefresh": "after the next Telangana Budget and the next CAG State Finances Audit Report.",
    "nextOfficialRelease": "CPI for December 2026 (MoSPI, expected around 12 January 2027)",
    "grocery": { "foodInflationYoY": 0.1005, "avgInflation2026": 0.0612 }
  },
  "verdict": {
    "level": "amber",
    "label": "Verdict: Stretched",
    "title": "…",
    "lines": ["<strong>…</strong> … (HTML allowed, keep glossary buttons)"]
  },
  "state": { "heroKpis": [], "household": {}, "debtKpis": [], "lenders": [], "debtTrend": [], "interestTrend": [], "…": "…" },
  "extra": { "compare": [], "goingWell": [], "myths": [], "means": {}, "cards": [] }
}
```

- `verdict.level` is `green`, `amber` or `red` and sets the traffic light.
- `state` is the former `STATE_DATA` object; `extra` is the former `EXTRA` object (neighbour comparison, What's going well, Myth vs Fact, "What this means for you" lines, share cards).
- `meta.nextOfficialRelease` is the text shown after "Already up to date — next official release:".

## Schema: `data/updates.json`

```json
{
  "lastChecked": "YYYY-MM-DD",
  "items": [
    {
      "date": "YYYY-MM-DD",
      "type": "data | story | no-change",
      "title": "Short English title",
      "summary": "Plain English, 1–2 sentences.",
      "te": { "title": "Telugu title", "summary": "Telugu summary" },
      "source": { "name": "Source name", "url": "https://…" }
    }
  ]
}
```

Items are shown newest first; only the latest 10 are listed. `te` is optional; without it the English text is shown in Telugu mode.

## Field-to-source mapping

| Field(s) | Source to check | How often it changes |
|---|---|---|
| `state.cpiMonthly2026`, `state.cpiCategories`, food inflation, `meta.grocery`, CPI row in `extra.compare`, food share card | MoSPI CPI press release (state-wise CPI), e.g. via indiainflation.com/cpi/state | Monthly, around the 12th |
| `state.jobKpis`, `state.youthUnemploymentTrend`, unemployment rows in `extra.compare` | MoSPI PLFS (annual and quarterly bulletins) | Quarterly / annual |
| EPFO items in `extra.goingWell` | EPFO monthly payroll data | Monthly |
| `state.heroKpis`, `state.household`, `state.debtKpis`, `state.lenders`, `state.promisesTable`, `state.revShortfalls2425`, debt / interest / deficit / education / health rows in `extra.compare`, `verdict` | Telangana Budget, FRBM statement, PRS Telangana Budget Analysis | Yearly, February / March |
| Off-budget debt, guarantees, audit findings in `state.debtTrend`, `state.efficiencyCases`, `verdict` | CAG State Finances Audit Report / Finance Accounts for Telangana | Yearly |
| Per-capita income row in `extra.compare`, per-capita KPI | RBI Handbook of Statistics on Indian States; Telangana Socio-Economic Outlook | Yearly |
| `state.interestTrend`, `state.opportunityCosts` | PRS budget analysis, CAG | Yearly |
| Story items in `updates.json` | Reputable news (The Hindu, Deccan Chronicle, etc.) or official releases about Telangana public finance | Daily |

## Daily refresh procedure

1. Pull the latest repo: `git pull origin main`.
2. Check each source above for a **new published figure** since `updates.json.lastChecked`.
3. Apply the rules:
   - Only change a number when an official or reputable source publishes a new figure, and always update its source and year alongside it.
   - Never invent a figure. If a figure cannot be confirmed, leave it unchanged.
   - If a number changes, update every place it appears: `data/telangana.json` (including `verdict`, `extra.means`, `extra.cards`, `extra.myths`), and any matching sentence written directly in `index.html`.
   - Add one `story` item per day only when there is genuinely relevant Telangana public-finance news, with a source link.
   - If a figure changed, add a `data` item describing what changed.
   - Otherwise update `lastChecked` only (optionally add a `no-change` item).
   - Keep items newest first.
4. Update `meta.lastUpdated` / `lastUpdatedDisplay` when figures change, and `meta.nextOfficialRelease` when the next expected release changes.
5. Refresh the inline fallback copies in `index.html` so the offline view matches:
   ```bash
   node -e '
   const fs=require("fs");
   let h=fs.readFileSync("index.html","utf8");
   const put=(id,file)=>{const j=fs.readFileSync(file,"utf8").trim().replace(/<\//g,"<\\/");
     h=h.replace(new RegExp("(<script type=\"application/json\" id=\""+id+"\">)[\\s\\S]*?(</script>)"),(m,a,b)=>a+j+b);};
   put("fallbackTelangana","data/telangana.json");
   put("fallbackUpdates","data/updates.json");
   fs.writeFileSync("index.html",h);'
   ```
6. Validate:
   ```bash
   python3 -m json.tool data/telangana.json > /dev/null && python3 -m json.tool data/updates.json > /dev/null
   python3 -m http.server 8765 &   # open http://localhost:8765/ and press "Check for latest numbers"
   ```
7. Commit and push:
   ```bash
   git add data/telangana.json data/updates.json index.html
   git -c user.name=aimpactni-create -c user.email=aimpactni-create@users.noreply.github.com commit -m "Daily refresh YYYY-MM-DD"
   git -c credential.helper= -c credential.helper='!/usr/local/bin/gh auth git-credential' push origin main
   ```
8. After GitHub Pages rebuilds (about a minute), confirm https://aimpactni-create.github.io/telangana-finance-dashboard/data/updates.json shows the new `lastChecked`.

## Telugu

New English text added to the page needs a matching entry in `window.TE_DICT` in `index.html`. Update items can carry their own `te` translation.
