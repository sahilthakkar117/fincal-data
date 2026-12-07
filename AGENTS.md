# FinCal data quality floor

Treat a single calendar date as something a person might plan their whole day around. The owner asks for the care of a favorite game in every tiny interaction and calls Graham’s number raised to infinity the floor. For a data change that means getting one fact exactly right, carrying its meaning all the way to the phone and making it easy to check.

- Match the issuer, instrument, event type, time zone and source. A press release and its conference call can have different times. An exchange settlement and a trading close can have different dates.
- Keep estimates, expected ranges, postponements and cancellations explicit. Preserve stable event identifiers when a publisher changes a fact so existing calendar entries can update safely.
- Check the whole affected family: the signed snapshot and the public calendar files. Verify payload hashes and signatures, date boundaries, calendar identifiers and coverage counts. Compare the files served to phones with the committed bytes.
- Preserve Git history and normal publisher updates. Explain gaps with the affected source and the last successful check. Avoid invented dates, coverage percentages or logos that belong to a different company.
