**Notice — 26 September 2026: please ignore the `status` column in the federal bills file.**

That column was not published by Congress. It was filled in by our own system — most rows simply say "active" — and it can be wrong: a bill the President has signed may still read "active". We have removed it from our site and our data services, and it will be removed from this file in a future release.

For where a bill stands, use `latest_action_text` and `latest_action_date`. Those are Congress.gov's own words and date for the bill's most recent action.

This copy of the federal bills file was last refreshed on 29 March 2026 and holds 6,242 bills, so it does not include later bills or actions. For 2,664 of those bills this copy records no latest action; look those bills up on Congress.gov.

# TIP Civic Data — U.S. Government Accountability Dataset

Nonpartisan civic accountability data from [Truth In Polling](https://truthinpolling.com) (501(c)(3) nonprofit).

Includes federal and state legislation, official voting records, and citizen approval ratings.

## Datasets

| File | Description | Rows |
|------|-------------|------|
| federal_bills | Federal legislation (119th Congress) with status; no AI summaries. `title_ai` is a short title written by AI. | 6,242 |
| state_bills | State legislation. Indiana bill rows are withheld while the file is rebuilt from Indiana's own records. | withheld |
| federal_officials | Members of Congress when the file was exported | 540 |
| state_officials | State legislators in Indiana. Indiana lawmaker rows are withheld while the file is rebuilt from the Assembly's current member list. | withheld |
| federal_floor_votes | Congressional roll call votes | 155,646 |
| state_floor_votes | State legislative roll call votes | 147 |
| citizen_approval | Citizen approval rows are withheld until the file counts only verified voters' ratings. | withheld |
| bill_vote_distributions | Aggregated citizen bill votes (no PII) | 186 |

Other states return as each reopens.

## Update Frequency

Updates are currently paused. Last refreshed: **2026-03-20** (oldest file) to **2026-12-20** (newest file).

## File Formats

Each dataset is available as CSV in the `data/` directory.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use with attribution.

Earlier versions of this dataset also hold state bill, legislator and vote data from LegiScan (https://legiscan.com), used under CC BY 4.0.

## Citation

```bibtex
@misc{tip_civic_data_2026,
  title={TIP Civic Data: U.S. Government Accountability Dataset},
  author={Truth In Polling, Inc.},
  year={2026},
  url={https://github.com/ForThePeople-TIP/tip-open-data},
  note={Civic accountability data}
}
```

## Also Available On

- [Hugging Face](https://huggingface.co/datasets/truthinpolling/tip-civic-data)
- [Kaggle](https://www.kaggle.com/datasets/danieleavestip/tip-civic-data)

## API Access

For real-time queries, use the [TIP Public API](https://truthinpolling.com/developers) — 36 REST endpoints, 31 MCP tools.

## Data Notes

- All citizen-facing data (approval ratings, bill votes) is **aggregated** — no individual voter data is included.
- The United States is a Constitutional Republic.
