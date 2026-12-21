# Do Dubai property ads pair payment plans with handover dates?

[Explore the comparison](https://qdnco-dubai-ad-research.streamlit.app/) · [Read QDnCo’s sampling method and limitations](https://qdnco.com/data/india-dubai-buyer-acquisition-report.html#comparison)

A buyer seeing an instalment offer may also want to know when the home will be ready. We counted ads that mentioned both details in two September 2026 Meta Ad Library samples.

| Audience and source data | Both details / all relevant ads | Both details / ads with payment plans |
| --- | ---: | ---: |
| [India, 29 September](https://qdnco.com/data/downloads/india-dubai-2026-09-29-ads.csv) | 75 / 521 (14.4%) | 75 / 379 (19.8%) |
| [UAE, 26 September](https://qdnco.com/data/downloads/dubai-meta-audit-2026-09-26-buy.csv) | 198 / 984 (20.1%) | 198 / 403 (49.1%) |

The gap widens when the denominator changes. Restricting the comparison to payment-plan ads removes 581 UAE ads and 142 India ads. The number mentioning both details stays the same.

The samples differ in collection date, search terms and advertisers. These figures describe the wording of the ads. They cannot establish campaign performance or buyer preference.

## Reproduce the comparison

Run these commands from the repository root in a Python virtual environment.

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The app reads [ad_counts.csv](ad_counts.csv). Divide `plan_and_handover_ads` by `relevant_ads` for the first measure and by `payment_plan_ads` for the second. Round percentages to one decimal place. Use the source links above to review the underlying records.

**Suggested citation**  
QDnCo (2026). *Dubai property advertising in India and the UAE*. September 26 and 29 Meta Ad Library samples. Include the audience, snapshot date and denominator when quoting a figure.
