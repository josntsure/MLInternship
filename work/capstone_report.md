# Capstone Report — Prioritizing Content Review Under Limited Capacity

- **Author:** Joswin Paolo M. Marcelo
- **Lane:** Lane 2, Refresh / Content Opportunity Scoring
- **Repo:** https://github.com/josntsure/MLInternship
- **Date:** December 23, 2026

## 0. Abstract

Content teams with limited review capacity need a principled way to decide which pages to examine first. This study evaluates whether learned rankers outperform a transparent rule-based baseline in prioritizing pages for review, using 22,006 pages from 30 clients in an anonymized search-performance sample, a proxy label of declining impressions (a decrease of more than 20% over 30 days), and five-fold validation in which entire clients were held out. A logistic regression ranker outperformed the rule on AUC (0.63 versus 0.53) and on precision among the top 200 pages (0.79 versus 0.63), relative to a random-list rate of 0.60. These gains are qualified: the top 50 pages of the gradient-boosted model came from a single client, and a content-only model performed close to chance (AUC 0.57), which suggests that most of the predictive signal derives from 90-day performance measures that overlap the label window. The findings are observational and intended to support decisions; they do not show that content refreshes cause recovery, and they should not be generalized beyond this sample.

## 1. Problem framing

Decision: 

Which pages should an editor review first, given capacity to review only K pages per cycle? Unit of analysis. One content page (one row per content_id), with trailing 90-day search and engagement measures.

Output: 

A ranked review queue: a score, one reason code, and a suggested action per page. Action a human takes. An editor reads the top K pages and chooses to refresh the content, rewrite the title and meta description, or monitor. 

Cost of a wrong call: 

A false positive spends a review slot on a page that was not declining. A false negative leaves a declining page unexamined until a later cycle. Capacity is fixed, so errors near the top of the queue matter most. 

Why data or ML at all: 

A fixed rule treats every page and client alike, yet decline rates run from 0.0 to 0.937 across clients, and my rule was close to chance (AUC 0.525). A learned ranking might combine many interacting signals better, but this was a hypothesis to test and not an assumption.

## 2. Data safety

Data used 

The anonymized starter dataset (30,000 pages, 44 columns, 32 clients). I keep pages with at least 100 impressions, which leaves 22,006 pages from 30 clients. The warehouse release was inspected only as a data-contract exercise (March 2026 partition: 9,841,378 daily rows from 55 clients, of which 4.2% have GA4 data available). No model was trained on it.

Deliberately excluded:

- trend_direction, trend_pct, impressions_last_30d, impressions_prev_30d: the label and its ingredients. trend_pct is exactly the change in impressions between the two 30-day windows (correlation 1.0).
- content_id, client_id: pseudonymous identifiers, used for grouping and splitting only, never as features.
- The content-generation fields, which are mostly missing.
- GA4 columns in the warehouse, because they are zero-filled before each client's GA4 start and only 4.2% of March rows have them.

## 3. Baseline

The rule. score = 100 × (0.55 × demand rank + 0.25 × stale flag + 0.20 × CTR gap), for pages with at least 100 impressions. The stale flag is on at 90 or more days since the last update. The CTR gap is how far a page's CTR sits below the median for its position tier (positions 1–20 only). Reason codes: stale_visible_page (refresh), low_ctr_good_position (rewrite title/meta), visible_no_flag (monitor), below_volume_floor (monitor, not scored).

Why it is a fair comparison: It uses the same pages, floor, folds, and metric as the models; its weights were set by judgment from two signal checks (staleness: MIXED; CTR vs position: MIXED) and were not fitted to the label, and it was evaluated once. It is also a weak baseline, so beating it is a low bar.

Its numbers (22,006 pages; random list 0.598): AUC 0.525 (fold range 0.41–0.64), average precision 0.606, P@20 0.70, P@50 0.60, P@200 0.625.

## 4. Model / analysis

Method and fit. Ranking, trained as classification on the proxy label. I compared logistic regression (readable), a depth-4 decision tree (readable rules) and gradient boosting (the complexity check). I chose logistic regression because it is the simplest model whose gain over the baseline survives a client-bootstrap check.

Features (59 after encoding). Content and profile: search_volume, competition, cpc, word_count, char_count, content_age_days, days_since_last_update, plus the categories competition_level, content_type, main_intent, age_tier, freshness_tier, word_count_tier. Performance, trailing 90 days: impressions_90d, clicks_90d, pageviews_90d, sessions_90d, users_90d, engaged_sessions_90d, ai_sessions_90d, scroll_events_90d (log-scaled), days_with_impressions, days_with_sessions, ctr, avg_position, engagement_rate, scroll_rate, ai_traffic_pct, plus impression_tier and position_tier. Missingness flags for word_count, search_volume, competition. Left out on purpose: everything listed in section 2.

Target. declining = 1 when trend_direction == "down", meaning impressions fell by more than 20% between the previous 30 days and the last 30 days. Pages with no earlier baseline count as not declining.

## 5. Evaluation

Split. Five folds with whole clients held out, the same folds for every method, and the baseline scored on the same held-out pages. Grouped by client because pages from one client share patterns, so a random split would flatter any model. A time-aware split was not possible, because the starter file is one 90-day snapshot with no dates.

Model vs baseline (random list 0.598):

- W04 rule baseline: AUC 0.525, P@20 0.70, P@50 0.60, P@200 0.625, with 6 clients in its top 50.
- Logistic regression: AUC 0.630, P@20 0.65, P@50 0.70, P@200 0.790, with 11 clients in its top 50.
- Decision tree (depth 4): AUC 0.615, P@20 0.90, P@50 0.84, P@200 0.675, with 7 clients in its top 50.
- Gradient boosting: AUC 0.647, P@20 0.80, P@50 0.82, P@200 0.780, with 1 client in its top 50.
- Logistic, content-only: AUC 0.546, P@20 0.70, P@50 0.70, P@200 0.455, with 4 clients in its top 50.

The client-bootstrap interval for the AUC gain of logistic over the rule is +0.018 to +0.148, so it excludes zero but is wide. Boosting's gain over logistic (-0.016 to +0.062) includes zero. The paper also reports a boosted-trees content-only variant (AUC 0.565).

Errors. Of the logistic model's top 200, 158 are declining and 42 are not. Twelve of those 42 are flat or new pages with no usable baseline, which the label counts as not declining, so part of the error comes from the label's definition. The rest are stable (16) or up (14), with median impressions (1,151) close to the whole top 200 (1,203), so they are not low-volume noise. The model is weakest on the highest-impression pages (AUC 0.56) and near chance on comparison and feedly articles (small groups of 366 and 352 pages).

## 6. Interpretation

- Logistic regression leans mainly on traffic measures (clicks, users, average position, sessions, impressions) by permutation importance on held-out clients. Boosting leans on average position, days with impressions, content age, impressions and CTR.
- These all cover the same 90 days that contain the label window, so they show association and not forecasting.
- Negative results: the rule was near chance; staleness gave a MIXED verdict; the content-only model barely beat chance, so content attributes alone carry little of the signal; and complexity did not clearly pay.
- Surprises: pages with a worse average position are scored as lower risk, which I have not explained, and the boosted model's best precision came entirely from one client.

## 7. Recommendation

Use the logistic model's queue to decide which pages an editor reads first. In its top 200 pages, 77 are flagged stale and visible (refresh), 53 show low CTR at a good position (rewrite title and meta description), and 70 carry no rule flag and go to human review. An editor would start with the top 20 to 50 pages, read each one, and treat every entry as a reason to look and not a prediction that an edit will work.

Confidence and limits. Moderate and directional. The evidence is 30 clients, one 90-day snapshot, and a label that overlaps the features. Fold-level AUC varies (logistic 0.61–0.65, boosting 0.62–0.73), precision at 20 rests on 20 pages, and scores are not calibrated. A cap on picks per client would be worth trying, but I did not test it.

## 8. Reproducibility

From a fresh clone:

git clone https://github.com/josntsure/MLInternship.git
cd MLInternship
pip install pandas numpy scikit-learn
python work/capstone_analysis.py      # reproduces the paper's numbers, writes work/outputs/capstone_results.json

Seeds: random_state=0 for the tree and boosting, random_state=0 for permutation importance, and default_rng(0) for the bootstrap. GroupKFold is deterministic, with no shuffling. Environment: Python 3, pandas 3.0.6, numpy 2.5.4, scikit-learn 1.9.1 (versions may differ in Colab).

No sealed or blind holdout is claimed. The warehouse's final month (June 2026) was never used, so there is no sealed-evaluation script to commit.

## 9. Acknowledgments & data credit

Built on the FlyRank ML Internship dataset. Thanks to the FlyRank team for the data and for guidance throughout the project.

---

> **Claims checklist before submitting:** observed / measured / directional / decision-support
> **Metrics vs. base rate:** report your task's base rate (majority-class %) next to any
> precision@K or accuracy — a high score can just be a high base rate. AUC / lift over
> baseline are the honest discrimination numbers.
> language everywhere · no causal claims without an experiment or causal design · no
> "predicted Google's algorithm" · no client-identifying details · numbers in this report
> match a fresh re-run.
