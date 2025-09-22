Bengali Crime Event Dataset – Law & Order, Governance & Social Issues (2025)
This dataset contains Bengali news headlines labeled for event understanding across crime, legal activity, governance, and social-issue contexts. Each record is a real-world headline with four aligned targets that capture the event’s type, place, actors, and outcome—useful for NLP research, media analytics, and policy insights.

All entries are curated from publicly available news headlines and manually standardized into consistent label spaces. Headlines are in Bengali, while labels are in English for broader usability. The data reflects reporting—not legal determinations—and is intended for research and aggregate analytics.

Categories Covered
Event Type (examples): Violence, Legal Activity, Financial Crimes, Social Issue, Others
Location (examples): Dhaka, Chattogram, Sylhet, Others (can be extended to districts/thanas)
Participants (examples): Political Person, Government Official, Armed Forces, Criminal, Gang, Businessman, Others
Action (examples): Arrest, Trial (incl. remand/court), Recovery, Legal Process (e.g., ACC/anti-corruption), Others
Dataset Structure
Total Headlines: TBD (user-provided collection)
Granularity: One headline per row (single event mention)
Fields per record
| Field | Description |
| Title | Bengali news headline (UTF-8) |
| EventType | High-level category (e.g., Violence / Legal Activity / Financial Crimes / Social Issue / Others) |
| Location | City/region tag (e.g., Dhaka / Chattogram / Sylhet / Others) |
| Participants | Actor group (e.g., Political Person / Government Official / Armed Forces / Criminal / Gang / Businessman / Others) |
| Action | Procedural state (e.g., Arrest / Trial / Recovery / Legal Process / Others) |

Key Features & Insights

Aligned multi-head labels: Four coordinated targets per headline enable joint or hierarchical modeling.
Low-resource utility: Bengali headlines with English labels support cross-lingual modeling and benchmarking.
Extendable geography: Free-form mentions can be mapped to districts/thanas using external gazetteers.
Potential Use Cases

Text Classification: Single-/multi-head prediction of Event Type, Location, Participants, and Action.
Information Extraction: Role/entity hints from headlines to explain actor labels.
**Trend Analytics: **Temporal patterns by city/actor/action (e.g., arrests, recoveries).
Policy/Media Studies: Aggregate reporting analysis across regions and actor groups.
Recommended Splits & Metrics
- Split: Stratified 70/15/15 (or 70/10/20) across EventType × Participants × Action; optionally use a temporal hold-out for generalization.
- Metrics: Macro-F1 (primary) per head; micro-F1/accuracy as secondary; confusion matrices & a simple rule-based consistency check (EventType ↔ Action) for diagnostics.
- Imbalance: Consider class weights, focal loss, or class-balanced sampling.

Licensing
Free to use, share, and adapt for research, educational, or personal projects. Please use responsibly and avoid individual attribution or predictive policing.

Suggested Citation:
Hossain, M.M., Hossain, M.S., Chaki, S., Rahman, M.S. and Ali, A.S., 2025, June. MaskNet: Enhancing Crime Event Detection with Feature Masking and Dynamic Attention. In 2025 2nd International Conference on Next-Generation Computing, IoT and Machine Learning (NCIM) (pp. 1-6). IEEE.
