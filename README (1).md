# Control Prompt Builder

A simple browser tool that generates the **Control / Trend Discovery** prompt used for surge-trend evaluation.

It produces a ready-to-copy prompt that asks an LLM to rank named entities by the sharpest rise in news attention over a 7-day window, compared with their usual level.

## Short description

Web-based prompt builder for the control trend-discovery task. Select a category, place, and snapshot time; copy the generated prompt; run it in an LLM with web search.

## What it does

- Builds the system + user prompt from fixed evaluation settings.
- Lets you vary only the category (`about`), place, and snapshot time (`as_of`).
- Outputs a markdown table request instead of JSON.
- Provides one-click copy for the full prompt, system prompt, or user prompt.

## Fixed values

| Placeholder | Value |
|---|---|
| `control_k` | 20 |
| `platform` | online news media |
| `period` | 7 days |
| `measure` | the number of articles that mention it |

## Variable inputs

| Input | Options |
|---|---|
| About (category) | 25 Google Trends-style categories, or none |
| Place | the world, United States, United Kingdom, Canada, Australia, Germany, France, Netherlands, Sweden, Finland, Japan |
| As of (UTC) | Date and time picker (defaults to current hour) |

## Output format

The generated prompt asks the LLM to return a markdown table:

```
Rank | Name | Entity Type | Why | Evidence URLs
```

- Rank 1 is the sharpest rise.
- Entity types: person, organization, product, place, event, or other.
- Why: one sentence on the event that caused the spike.
- Evidence URLs: real supporting links (do not invent).

## How to use

1. Open the page:  
   https://krishnaprasad-mw.github.io/LLMTrends-Prompt-Builder/control-prompt-builder.html
2. Select the category (About), place, and snapshot time.
3. Review the live prompt preview.
4. Click **Copy prompt** (or copy system / user separately).
5. Paste into an LLM that supports web search (e.g. Claude, ChatGPT, Grok).
6. Collect the table result for comparison against Trend Center.

## Prompt logic

The prompt instructs the model to:

- Use web search to find what actually surged.
- Rank entities whose attention rose most sharply in the window versus their usual level.
- Allow constantly popular entities only when a specific event caused a spike.
- Return fewer than 20 items rather than invent results when evidence is thin.

## Files

- `control-prompt-builder.html` — self-contained single-file tool (no build step).

## Notes

- The window is defined as the 7 days ending at the selected `as_of` UTC time.
- No baseline formula, `g` value, or numeric surge score is used. Ranking is by judgement of sharpest rise.
- Results are intended for rank-order comparison against Trend Center, not for matching exact surge numbers.
