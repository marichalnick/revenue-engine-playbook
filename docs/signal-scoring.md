# Signal scoring model

Goal: rank accounts so the best ones get personal attention today, and the rest get the right amount of effort later. The model is deliberately simple so it can live in a spreadsheet, a Clay formula or an n8n Code node.

```
priority = fit_score x signal_score x freshness / 100
```

All three parts are explained below, followed by a worked example and implementation snippets.

---

## 1. Fit score (0-100)

Fit answers: *if this account had the problem, would they be a good customer?* Fit changes slowly, so compute it once and refresh monthly.

| Criterion | Points | How to score |
|---|---|---|
| Company size in ICP band | 0-25 | 25 inside the band, 10 adjacent, 0 outside |
| Industry / vertical | 0-20 | 20 core vertical, 10 secondary, 0 not served |
| Geography / language | 0-15 | 15 core market, 5 reachable, 0 not served |
| Tech / environment match | 0-20 | 20 uses a required or complementary technology, 0 incompatible |
| Persona reachable | 0-20 | 20 named buyer found and verified, 10 only adjacent role, 0 none |

**Hard disqualifiers** set fit to 0 regardless of points: existing customer, open opportunity owned by someone else, competitor, on the suppression list, explicit opt-out, sanctioned or excluded sector.

---

## 2. Signal score (0-100)

Each signal type has a **base weight** (how strongly it predicts a buying conversation for *your* product) and a **half-life** (how fast it loses value). Start with the defaults below, then recalibrate after ~200 contacted accounts using reply and meeting rates per signal.

| Signal | Base weight | Half-life (days) | Notes |
|---|---|---|---|
| Engagement: pricing or demo page visit (identified account) | 90 | 3 | Act within 24-48 hours |
| New executive in the buying persona (e.g. CISO, CTO) | 80 | 45 | New leaders review vendors in their first months |
| Former champion joined a new company | 80 | 60 | Warmest cold signal there is |
| Hiring for roles that imply your problem | 70 | 30 | Count matters: 3 relevant roles > 1 |
| Regulation with a near deadline that your product helps with | 65 | 90 | Decays slowly but anchor to the deadline date |
| Funding round (Series A+) | 60 | 45 | Stronger when paired with hiring |
| Tech adoption or removal in your category | 60 | 60 | Removal of a competitor is stronger than generic adoption |
| Expansion: new office, new market, M&A | 50 | 60 | |
| Content engagement (webinar, download) | 45 | 14 | |
| Generic news mention | 20 | 14 | Use mostly as personalisation material |

**Combining signals on one account:**

```
signal_score = min(100, strongest_weight + 0.25 x sum(other_weights))
```

Only count **independent** signals (a funding round and the press release about it are one signal, not two).

**Negative signals** subtract after combining:

| Negative signal | Adjustment |
|---|---|
| Layoffs in the last 90 days | -30 |
| Bought a competitor in the last 12 months | -40 |
| Hiring freeze announced | -25 |
| Contacted in the last 90 days with no reply | -20 |

---

## 3. Freshness (0-1)

Each signal decays exponentially from the day it was observed:

```
freshness = 0.5 ^ (days_since_signal / half_life)
```

| Days since signal (half-life 45) | Freshness |
|---|---|
| 0 | 1.00 |
| 11 | 0.84 |
| 22 | 0.71 |
| 45 | 0.50 |
| 90 | 0.25 |

Use the freshness of the **strongest** signal. For regulation signals, compute days relative to the deadline instead (closer deadline = higher freshness).

---

## 4. Tiers and actions

| Tier | Priority | Action | SLA |
|---|---|---|---|
| A | >= 50 | Personal research, hand-written first line, multichannel (LinkedIn + email + phone where lawful) | Within 48 hours |
| B | 30-49 | Signal-specific sequence, light personalisation | Within 7 days |
| C | 10-29 | Nurture: content, events, re-score weekly | No outreach |
| D | < 10 | Ignore until a new signal appears | |

---

## 5. Worked example

Account: a 120-person B2B software company, core vertical, core market.

| Part | Value | Reason |
|---|---|---|
| Fit | 80 | Size 25, industry 20, geography 15, tech 10 (adjacent), persona 10 (only adjacent role verified) |
| Signals | New CTO (80), hiring 3 platform engineers (70) | Independent |
| Signal score | min(100, 80 + 0.25 x 70) = **97.5** | |
| Negative signals | None | |
| Freshness | New CTO announced 11 days ago, half-life 45: **0.84** | |
| **Priority** | 80 x 97.5 x 0.84 / 100 = **65.5** | **Tier A** |

Same account with only the hiring signal, 30 days old: signal 70, freshness 0.5 → 80 x 70 x 0.5 / 100 = **28** → Tier C. This is the point of the model: the same company is "call today" or "not now" depending on what just happened.

---

## 6. Implementation snippets

### Spreadsheet (Google Sheets)

Assume columns: `B` fit, `C` strongest weight, `D` sum of other weights, `E` negative adjustment, `F` days since strongest signal, `G` half-life.

```
Signal score:  =MAX(0, MIN(100, C2 + 0.25*D2) + E2)
Freshness:     =POWER(0.5, F2/G2)
Priority:      =B2 * H2 * I2 / 100        (H = signal score, I = freshness)
Tier:          =IFS(J2>=50,"A", J2>=30,"B", J2>=10,"C", TRUE,"D")
```

### JavaScript (n8n Code node or Clay formula)

```javascript
const WEIGHTS = {
  pricing_visit: { w: 90, hl: 3 },
  new_exec: { w: 80, hl: 45 },
  champion_moved: { w: 80, hl: 60 },
  hiring: { w: 70, hl: 30 },
  regulation: { w: 65, hl: 90 },
  funding: { w: 60, hl: 45 },
  tech_change: { w: 60, hl: 60 },
  expansion: { w: 50, hl: 60 },
  content: { w: 45, hl: 14 },
  news: { w: 20, hl: 14 },
};

function score(account) {
  // account.signals = [{ type: 'new_exec', days: 11 }, ...]
  // account.negative = total negative adjustment (<= 0)
  if (account.disqualified) return { priority: 0, tier: 'D' };
  const sigs = account.signals
    .filter((s) => WEIGHTS[s.type])
    .map((s) => ({ ...s, ...WEIGHTS[s.type] }))
    .sort((a, b) => b.w - a.w);
  if (sigs.length === 0) return { priority: 0, tier: 'D' };

  const [top, ...rest] = sigs;
  const signalScore = Math.max(
    0,
    Math.min(100, top.w + 0.25 * rest.reduce((s, x) => s + x.w, 0)) + (account.negative || 0)
  );
  const freshness = Math.pow(0.5, top.days / top.hl);
  const priority = (account.fit * signalScore * freshness) / 100;
  const tier = priority >= 50 ? 'A' : priority >= 30 ? 'B' : priority >= 10 ? 'C' : 'D';
  return { priority: Math.round(priority * 10) / 10, tier, signalScore, freshness };
}
```

---

## 7. Calibration

The default weights are a starting hypothesis. Recalibrate every quarter:

1. Export contacted accounts with their strongest signal type.
2. Per signal type, compute positive reply rate and meeting rate (need roughly 30+ contacts per type to say anything).
3. Set new weight proportional to meeting rate, normalised so the best signal is 90.
4. Check half-lives: plot meeting rate against days-since-signal; set half-life where the rate halves.
5. Drop signals that do not beat the no-signal baseline.

Keep a changelog of weight changes so results stay comparable over time.
