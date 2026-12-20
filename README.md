# InstAds Social Media Toolkit

Which post should you repeat? A post with 72 actions from 1,200 accounts reached has a 6% engagement rate. One with 120 actions from 3,000 reached has a 4% rate. Choose the first for efficiency or the second for total interactions.

Open **index.html** in your browser. Replace the examples with your numbers and save a text summary. The calculator runs offline and sends no metrics to a server.

| Tool | Calculation |
| --- | --- |
| Engagement | Actions divided by reach for two posts, with the gap in percentage points |
| Growth | Remaining net followers divided by weeks, rounded up |
| Sponsorship | Higher of CPM value and production minimum, plus usage and exclusivity fees |
| YouTube | Views multiplied by creator RPM per thousand |
| Campaign budget | Daily spend after production and reserve, with projected clicks and conversions |

Currency settings change the unit only. Estimates depend on your inputs. Use comparable posts and consistent time periods.

## Agent skills

Use the **creator-metrics** folder for rate and cost estimates or **content-studio** for bios and timed video plans. Each includes a SKILL.md file for compatible assistants. To install with the skills CLI, run `npx skills add instadsagency-glitch/instads-social-media-toolkit` from a local checkout and select your preferred assistant.

## Python example

Run from the repository root with Python 3. No additional Python packages are required.

```sh
echo '{"mode":"engagement","basis":"reach","interactions":72,"reach":1200}' | python3 skills/creator-metrics/scripts/metrics.py
```

Expected rate is 6%. The skill guide includes the other four input formats.

Created by [InstAds](https://instads.agency).

## Checks

With Node.js installed, run `node test.js` in the repository root to check the five web formulas against their example values and edge cases. No dependency installation is needed.
