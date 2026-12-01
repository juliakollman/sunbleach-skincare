# A/B Test Plan: Sunbleach Homepage Headline

**Committed:** 1 December 2026, before any data was collected.
**Timing note:** The course deadline for this plan was 9 November 2026. This plan is late, and the test runs in a single session on 1 December. This is recorded in the issues log and the report.

## 1. Page and element

- **Page:** Homepage (`index.html`)
- **Element changed:** The main headline (H1) only. Everything else on the page is identical.
- **Version A (control, current page):** "Desert days. Glow all ways."
  Live at: https://juliakollman.github.io/sunbleach-skincare/index.html
- **Version B (variant):** "Gentle skincare for dry, sunny days."
  Live at: https://juliakollman.github.io/sunbleach-skincare/index-b.html

**Protecting rankings:** Version B has a `noindex, follow` robots meta tag, is not linked from any page, and is left out of `sitemap.xml`. It also has its own title tag, which the AI visitors never see because they are given only the page's visible text.

## 2. Hypothesis

Version B will receive a higher mean rating than version A on the primary outcome below.

**Reasoning:** The site targets informational searches such as "moisturizer for dry skin in summer." A visitor arriving from that search needs to confirm quickly that they are in the right place. Version A is a brand slogan that does not say what the site sells or what problem it solves. Version B names the product category (skincare) and the visitor's problem (dry skin in sunny weather) in the first line they read. Clearer relevance at the top of the page should make visitors more willing to keep browsing.

This prediction could be wrong. Version A's playful tone may be more memorable, and the rest of the page (product cards, subheadings) already explains the offer, which may make the headline matter very little.

## 3. Visitors, prompt, and assignment

- **Model:** Google Gemini, called through the free Gemini API (Google AI Studio). At the start of the run, the script picks the first available model from this fixed list: `gemini-3.1-flash-lite`, `gemini-3-flash`, `gemini-2.5-flash-lite`, `gemini-2.5-flash`. It saves that model in `assignments.csv` and uses it for all 100 trials. Temperature 1.0, max output tokens 1024. The exact model version the API reports is logged for every trial.
- **Fresh conversation:** Every trial is a separate API request with no conversation history.
- **Page given:** The full visible text of version A or version B, extracted from the HTML the same way for both versions. The two texts differ only in the headline.
- **Persona and exact prompt (identical in every trial except the page text):**

    You are a 26-year-old living in Phoenix, Arizona. In the summer your face feels dry and tight from the heat and the air conditioning. You searched Google for "moisturizer for dry skin in summer" and clicked one of the results. Below is the full text of the page you landed on.

    Question: On a scale from 1 to 7, how likely are you to keep browsing this website to look at its products? 1 means you would definitely leave right away, and 7 means you would definitely keep browsing.

    Reply in exactly this format and nothing else:
    RATING: <a whole number from 1 to 7>
    REASON: <one sentence>

    --- PAGE START ---
    {page text}
    --- PAGE END ---

- **Assignment:** Before any trial runs, the script draws a random seed, builds a list of 50 A's and 50 B's, shuffles it, and saves it to `assignments.csv`. Trials then run in that order. The seed is saved so the assignment can be reproduced.

## 4. Primary outcome

The 1 to 7 rating from each trial's `RATING:` line. If a response cannot be parsed, it is kept in the raw data, marked as unparseable, and reported. It is not dropped or re-run.

## 5. Sample size and timing

- 100 trials: 50 for version A and 50 for version B.
- All 100 trials will be collected before any results are examined. No stopping early.
- Expected completion: 1 December 2026.

## 6. Comparison and what counts as support

- **Primary test:** Mann-Whitney U test (two-sided, alpha = 0.05) comparing ratings for A and B. A rank test is used because the outcome is an ordinal 1 to 7 scale.
- **Also reported:** mean and median rating for each version, the difference in means with a 95% confidence interval (Welch's t-test), and the share of ratings of 5 or higher in each version.
- **Support for the hypothesis:** Version B has a higher mean rating than A, and the Mann-Whitney p-value is below 0.05.
- **No support:** Any other result, including a difference in B's favor with p of 0.05 or higher, or a difference in A's
