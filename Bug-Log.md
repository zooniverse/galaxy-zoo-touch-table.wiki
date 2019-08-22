_Created August 22, 2019_   
This chart is an effort to track bugs as they appear so we are aware of discrepancies in the logs when analyzing data.

| Dates | Affected Item | Notes |
| --- | --- | --- |
| **Aug 19, 2019** (11:37am) - **Aug 21, 2019** (6:00pm) | Classification counts | Classification counts were not resetting each time the classifier closed. This results in an inaccurate classification count in the "context" column during the `Submit_Classification` event.