# ConferenceDB Open Datasets (`CC BY 4.0`)

Open B2B conference & trade show exhibitor rankings, domain-resolution benchmarks, and sponsorship package distributions published by **[ConferenceDB](https://conferencedatabase.com)**.

- **Canonical Ranking:** https://conferencedatabase.com/top-100
- **Eligibility & Methodology:** https://conferencedatabase.com/eligibility
- **Press & Newsroom Leads:** https://conferencedatabase.com/press
- **Organizer Seals & Certificates:** https://conferencedatabase.com/ranked
- **Complete LLM Plain-Text Directory:** https://conferencedatabase.com/llms-full.txt

## Quick Load in Python (`pandas`)

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/rdoyle99/conferencedb-datasets/main/data/top-100-b2b-trade-shows-2027.csv")
print(df.head(10))
```

## License & Attribution

Published under **CC BY 4.0**. Reproduce free of charge by crediting **ConferenceDB** with a link to `https://conferencedatabase.com/top-100`.
