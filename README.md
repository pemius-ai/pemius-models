# pemius-models

Model catalog and pricing for the Pemius API.

- Base URL: https://pemius.com/v1
- Website: https://pemius.com
- Examples: https://github.com/pemius-ai/pemius-examples

**updated_at:** 2026-12-20

## Models and pricing

| Model | Provider | Category | Endpoint | Capabilities | Credit rate (RUB) | Input credits | Input (RUB) | Output credits | Output (RUB) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `gpt-5-2` | openai | chat | `/v1/chat/completions` | `text`, `streaming`, `tools`, `json` | 0.49 | 166.12 | 81.40 | 1321.43 | 647.50 |

## Files

- [`models.json`](models.json) - machine-readable model catalog.

## Notes

- `input_rub` and `output_rub` are calculated from credits using `credit_rate_rub`.