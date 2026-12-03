# LLM Trends Prompt Builders

Browser tools that generate ready-to-copy prompts for surge-trend evaluation.

## Tools

| Tool | File | Purpose |
|---|---|---|
| Control Prompt Builder | `control-prompt-builder.html` | Product-team control / trend-discovery prompt |
| Surge Prompt Builder | `surge-prompt-builder.html` | Version 2 judgement-based surge prompts (Worldwide and Location) |

---

## Control Prompt Builder

Generates the Control / Trend Discovery prompt.

Select a category, place, and snapshot time. The tool builds a prompt that asks an LLM to rank named entities by the sharpest rise in news attention over a 7-day window.

**Link**  
https://krishnaprasad-mw.github.io/LLMTrends-Prompt-Builder/control-prompt-builder.html

### Fixed values

| Placeholder | Value |
|---|---|
| `control_k` | 20 |
| `platform` | online news media |
| `period` | 7 days |
| `measure` | the number of articles that mention it |

### Variable inputs

| Input | Options |
|---|---|
| About (category) | 25 Google Trends-style categories, or none |
| Place | the world, United States, United Kingdom, Canada, Australia, Germany, France, Netherlands, Sweden, Finland, Japan |
| As of (UTC) | Date and time picker (defaults to current hour) |

### Output format

```
Rank | Name | Entity Type | Why | Evidence URLs
```

- Rank 1 is the sharpest rise.
- Entity types: person, organization, product, place, event, or other.
- Why: one sentence on the event that caused the spike.
- Evidence URLs: real supporting links (do not invent).

### How to use

1. Open the link above.
2. Select the category, place, and snapshot time.
3. Review the live prompt preview.
4. Click **Copy prompt**.
5. Paste into an LLM that supports web search.
6. Collect the table for comparison against Trend Center.

---

## Surge Prompt Builder (Version 2)

Generates the judgement-based surge ranking prompts for Worldwide and Location runs.

Select the mode, category, location (for Location mode), and snapshot time. The window is set automatically as the 168 hours ending at the snapshot.

**Link**  
https://krishnaprasad-mw.github.io/LLMTrends-Prompt-Builder/surge-prompt-builder.html

### Modes

- **Worldwide** — no location dropdown
- **Location** — location dropdown appears

### Variable inputs

| Input | Options |
|---|---|
| Category | 25 Google Trends-style categories |
| Location | France, Sweden, Netherlands, Japan, Australia, Germany, United States, Finland, United Kingdom, Canada (Location mode only) |
| Snapshot (UTC) | Single date-time picker. Window start = snapshot − 168h; window end = snapshot |

### Output format

```
Rank | Entity Name | Entity Type | peak_date | ... | Driver
```

- Rank by sharpest rise compared with the entity’s usual level.
- `peak_date`: event date inside the window (YYYY-MM-DD).
- Topic type is excluded. Places are allowed.
- Category classifies the articles, not the entity.

### How to use

1. Open the link above.
2. Choose Worldwide or Location.
3. Select category (and location if needed).
4. Set the snapshot time.
5. Confirm the calculated window.
6. Click **Copy Prompt**.
7. Paste into an LLM with web search.

---

## Notes

- Both tools produce judgement-based rankings. They do not use a surge formula, `g` value, or numeric baseline.
- Results are intended for rank-order comparison against Trend Center.
- Each tool is a single self-contained HTML file. No build step is required.
