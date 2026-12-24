# Malaysia public holidays 2027 by state

Every 2027 public holiday in Malaysia for all 13 states and 3 federal territories, as one CSV file and one ICS calendar file per state.

Maintained by [Malaysia Calendar](https://malaysiacalender.com/malaysia-public-holiday-2027/), which also has a [free printable 2027 calendar](https://malaysiacalender.com/calendar-malaysia-2027/).

## Files

| File | What it is |
|---|---|
| `malaysia-public-holidays-2027-by-state.csv` | 345 rows, one per holiday per state |
| `ics/` | 16 calendar files to import into Google Calendar, Apple Calendar or Outlook |

## CSV columns

| Column | Meaning |
|---|---|
| `date` | Date in YYYY-MM-DD format |
| `day` | Day of the week |
| `state` | State or federal territory |
| `state_code` | ISO 3166-2 code, such as MY-10 for Selangor |
| `holiday` | Name in English |
| `holiday_ms` | Name in Malay |
| `type` | `federal`, `state` or `replacement` |
| `subject_to_change` | `yes` if the date may still move |
| `source` | Where this dataset is published |

## Before you rely on it

- The holidays follow the [official 2027 list from the Prime Minister's Department](https://www.kabinet.gov.my/storage/2026/08/HKA_2027.pdf) (PDF).
- Rows with type `replacement` are not on that list. They are worked out from the usual rule for holidays that fall on a weekly rest day or on another holiday. Check them with your state or employer, especially 8 June 2027.
- Hari Raya, Ramadan and Deepavali dates can change.

## Example

```python
import pandas as pd

df = pd.read_csv("malaysia-public-holidays-2027-by-state.csv", parse_dates=["date"])
print(df[df["state"] == "Selangor"][["date", "holiday", "type"]])
```

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it freely and credit Malaysia Calendar with a link to https://malaysiacalender.com.
