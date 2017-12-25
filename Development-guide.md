Making end to end testing I've learned some things to consider in development:
- Method `ticker()` can returns `None` on certain parameters: `24h_volume_usd`, `market_cap_usd`, `available_supply`, `total_supply`, `max_supply`, `percent_change_1h`, `percent_change_24h`, `percent_change_7d`.
