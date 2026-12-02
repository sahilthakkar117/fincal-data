# FinCal calendar data

FinCal publishes financial event dates, source links and calendar subscriptions here. The Android app reads a signed snapshot and keeps a copy for offline use.

| Calendar | Subscription |
| --- | --- |
| Energy desk, including ICE expiries and petroleum reports | [Energy desk](https://sahilthakkar117.github.io/fincal-data/fincal-energy.ics) |
| U.S. economic releases | [Economy](https://sahilthakkar117.github.io/fincal-data/fincal-macro.ics) |
| CME contracts and exchange holidays | [CME](https://sahilthakkar117.github.io/fincal-data/fincal-cme.ics) |
| New York Harbor heating oil (ULSD) | [ULSD](https://sahilthakkar117.github.io/fincal-data/fincal-ulsd.ics) |

Paste a subscription link into your calendar's “From URL” or “Subscribe” option to receive future updates. Your calendar provider sets the refresh interval.

[FinCal 1.2 data](https://sahilthakkar117.github.io/fincal-data/v2/manifest.json) includes the energy desk. [Earlier versions](https://sahilthakkar117.github.io/fincal-data/manifest.json) use the root snapshot. Each manifest names its payload and reports which sources answered. Individual events carry their publisher, date precision and source link. Company listings and issuer notices have separate coverage.

The collector lives in the FinCal app repository. It polls on a schedule and publishes a normal Git commit. The production signing key stays in GitHub Actions. Government, exchange and issuer schedules can change after publication.
