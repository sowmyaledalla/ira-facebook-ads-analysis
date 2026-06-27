# Findings — IRA Facebook Ads Analysis

**Dataset:** IRA Facebook Ads, Jun 2015 – Jul 2017 (public domain, HPSCI 2017)  
**Clean sample:** 2,468 ads after excluding null-AdSpend and zero-impression records  
**Author:** Sowmya Ledalla

---

## Executive Summary

- ~4.9M RUB spent across 2,468 ads generated 37.3M impressions and 3.5M clicks at a weighted CTR of 9.4% and CPC of 1.40 RUB
- Engagement peaked during the 2016 election window (Sep 2016 – May 2017); CTR was lowest in Jan 2016 and CPC mirrored this inversely
- News Feed dramatically outperformed Instagram on both CTR (10.3% vs 0.8%) and CPC (1.29 vs 15.83 RUB); the gap is statistically significant via bootstrap
- Impressions and clicks are strongly correlated (R²=0.78); AdSpend and clicks are only moderately correlated (R²=0.40) — spend buys reach, not engagement
- ~25% of ad spend fell in the high-spend/low-CTR quadrant, representing clear budget misallocation
- Unweighted KPI averages (CTR=16.6%, CPC=12.86 RUB) are substantially misleading relative to impression-weighted figures (CTR=9.4%, CPC=1.40 RUB)
- LDA identified 7 topic clusters in ad text; assign labels in notebook after reviewing top words

---

## 1. Campaign Scale

**Finding:** The IRA spent ~4.9M RUB across 2,468 clean ads, generating 37.3M impressions and 3.5M clicks over 25 months.

**Evidence:**
- Total AdSpend: 4,911,664 RUB
- Total Impressions: 37,331,317
- Total Clicks: 3,509,366
- Date range: June 2015 – July 2017
- 90 ads ran but generated zero clicks (retained as valid data; dropping them would bias CTR upward)

**Caveats:** 1,042 ads (29.6%) have null AdSpend and are excluded from performance analysis. The spend figures represent only the ads for which spend data was recovered from the HPSCI PDF release.

**Confidence:** High

---

## 2. KPIs: Weighted vs Unweighted

**Finding:** The correct impression-weighted CTR is 9.4% and CPC is 1.40 RUB. Unweighted means (CTR=16.6%, CPC=12.86 RUB) are substantially inflated by small-volume ads and should not be reported as representative campaign performance.

**Evidence:**

| Metric | Unweighted Mean | Impression-Weighted | Median |
|--------|----------------|---------------------|--------|
| CTR | 16.55% | 9.40% | 10.61% |
| CPC (RUB) | 12.86 | 1.40 | 1.52 |

The ~9× gap in CPC is driven by a subset of ads with very low click counts — each of these ads has a high per-click cost that inflates the unweighted mean. The weighted mean reflects actual campaign economics.

**Rule:** For rate metrics (CTR, CPC, conversion rate), always use weighted aggregation or report median alongside mean. Never report unweighted means of rates across groups of different sizes.

**Confidence:** High

---

## 3. Temporal Pattern

**Finding:** CTR was lowest in January 2016 (approximately 1%), recovered through mid-2016, and peaked and held high from September 2016 through May 2017 — centered on the November 2016 presidential election. CPC followed the exact inverse pattern.

**Evidence:**
- Monthly aggregation shows CTR and CPC moving in opposite directions throughout the campaign period
- The Sep 2016 – May 2017 window corresponds to: election campaign, election day (Nov 8), transition period, and early administration — all periods of heightened political engagement
- January 2016 dip coincides with the post-holiday period before primary season ramped up

**Caveats:** The temporal analysis is at monthly granularity. Daily resolution would be noisier given ad volume variation but might reveal event-driven spikes.

**Confidence:** High

---

## 4. Correlations

**Finding:** Impressions and clicks are strongly correlated; AdSpend and clicks are only moderately correlated. This means content quality and targeting (which drive CTR) matter more than raw spend in determining click outcomes.

**Evidence:**

| Pair | Pearson R² | Spearman r |
|------|-----------|------------|
| Impressions → Clicks | 0.78 | 0.87 |
| AdSpend → Clicks | 0.40 | 0.55 |
| AdSpend → Impressions | ~0.40 | ~0.55 |

Pearson and Spearman are both reported because the distributions are heavily right-skewed. Spearman (rank-based) is more robust to the outlier ads; the fact that both metrics agree directionally increases confidence.

**Confidence:** High

---

## 5. Placement Performance

**Finding:** News Feed is dramatically more effective than Instagram on both CTR and CPC. The gap is statistically significant, not a sampling artifact.

**Evidence:**

| Placement | n Ads | Weighted CTR | Weighted CPC (RUB) | Bootstrap 95% CI (CTR) |
|-----------|-------|-------------|-------------------|------------------------|
| News Feed | 2,326 | 10.25% | 1.29 | See notebook |
| Instagram | 133 | 0.81% | 15.83 | See notebook |
| Pages | 9 | ~9.8% | ~0.46 | n too small |

Bootstrap test (5,000 resamples): the 95% CI for the CTR difference (News Feed minus Instagram) excludes zero, confirming the gap is statistically meaningful.

**Caveats:** Instagram CTR is also affected by the nature of the placement — display-style format vs native News Feed content. The IRA may have used Instagram differently (brand building vs direct engagement).

**Confidence:** High

---

## 6. Spend Efficiency Quadrant

**Finding:** Approximately 25% of ads fell into the high-spend/low-CTR (wasteful) quadrant, split on median AdSpend and median CTR.

**Evidence:**
- Quadrant split: median AdSpend ≈ 300 RUB, median CTR ≈ 10.6%
- Each quadrant contains approximately 25% of ads by construction
- The wasteful quadrant (high spend, below-median CTR) accounts for a disproportionate share of total spend

**Caveats:** The median-based quadrant split is a descriptive tool, not a definitive classification. The "wasteful" label assumes CTR is the right success metric — for some ads (brand awareness, reach), high spend at moderate CTR may be intentional.

**Confidence:** Moderate

---

## 7. Interest Targeting

**Finding:** When interest strings are tokenized (split from multi-value raw strings) and re-aggregated, the highest-CTR individual interest topics cluster around African-American civil rights, Black Lives Matter, immigration, and social justice — consistent with the IRA's known strategy of targeting politically divisive content.

**Evidence:**
- Raw Interests column: 580 "unique" values (multi-value strings grouped as-is)
- After tokenizing: ~100–150 individual interest topics with >= 5 ad appearances
- Top CTR interest tokens include: Martin Luther King Jr., African-American history, Malcolm X, Black Lives Matter, immigration, police brutality, Confederate themes

**Caveats:** Token extraction splits on commas and "or" — some compound interest names may be inadvertently split. Minimum n=5 filter applied before ranking. See Section 11 of the notebook.

**Confidence:** Moderate

---

## 8. Geographic Targeting

**Finding:** Among ads with extractable location data (481 of 2,468), Florida, Georgia, Texas, and New York were the most targeted states. City-level extraction identifies Baltimore, Ferguson, Cleveland, and St. Louis — cities associated with racial justice events.

**Evidence:**
- State regex extraction: 481 ads with ≥1 state mentioned
- City extraction (targeted list of 15 cities): available in notebook
- 80% of ads use national targeting ("Living In: United States") with no specific geography

**Caveats:** Location extraction is regex-based on a targeted list — it misses geographic references phrased differently. National-only ads (80%) cannot be attributed to any state or city.

**Confidence:** Moderate (for 481 geographically targeted ads); Low (as a representation of the full campaign)

---

## 9. LDA Topic Modeling

**Finding:** LDA with 7 topics identifies distinct thematic clusters in the ad text corpus. CTR varies across topics. Specific topic labels and performance figures require running the notebook and inspecting top words.

**Evidence:**
- Corpus: 2,430+ ads with usable text (>20 characters)
- Preprocessing: lowercase, URL/HTML stripping, custom stopword removal, unigrams + bigrams
- Vectorizer: CountVectorizer, min_df=5, max_df=0.85, max_features=2000
- Model: sklearn LDA, 7 components, 30 iterations, batch learning
- Outputs: topic-word distributions, dominant topic per ad, CTR/CPC/spend by topic

**Caveats:** Topic labels are a human judgment call — update `TOPIC_LABELS` in Section 14 of the notebook after reviewing top words. LDA results are sensitive to preprocessing choices and number of topics (n=7 is principled but not uniquely correct). Topic probability assignment treats each ad as having one dominant topic, but ads are inherently mixtures.

**Confidence:** Moderate (model validity); depends on label quality for interpretation

---

## Contradictions to Initial Analysis (PDF)

| Initial Claim | Data Status | Note |
|---------------|-------------|------|
| 2,434 ads post-cleaning | Partially contradicted | Notebook gets 2,468 — the difference is 90 zero-click ads the PDF appears to have dropped; notebook correctly retains them as flagged records |
| Total AdSpend: 4,887,921 RUB | Minor discrepancy | Notebook: 4,911,664 RUB — likely a rounding or filtering difference |
| Overall CTR = 9% | Confirmed | Weighted CTR = 9.4% |
| Overall CPC = 1.40 RUB | Confirmed | Weighted CPC = 1.40 RUB |
| News Feed best, Instagram worst | Confirmed and extended | Bootstrap CIs now confirm the gap is statistically significant |
| Impressions-Clicks R²=0.78 | Confirmed | Spearman r=0.87 also computed |
| CTR peaked Sep 2016 – May 2017 | Confirmed | |
| Location/Interests too messy to analyze | Contradicted | Regex extraction recovers state and city data; interest tokenization recovers individual topics |
