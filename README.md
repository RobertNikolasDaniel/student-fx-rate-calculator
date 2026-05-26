# student-fx-rate-calculator
Reworking of the FX Futures formula to isolate the foreign rate variable

This project was part of my "quant market update" series on linkedin

Today I wanted to estimate the SONIA rate basaed on fx futures, which are priced as

- FutFar = FutNear*e^((RateDom-RateFor)^(time/360))

And isolated the Foreign Rate Variable

- RateFor = RateDom - (ln(FutFar/FutNear)/(time/360))

Which given my input variables
- 6BZ26:CME (Schwab)
- 6BM26:CME (Schwab)
- SOFR
- Days To Expiry (DTE)

And my isolated output:
- SONIA

The context dependant formula became

- SONIA = SOFR - (ln(ZBZ26:CME/ZBM26:CME)/(DTE/360))

When solved I calculated SONIA to be:
- 3.6971%

Which was within 4 basis points of the FRED quoted SONIA:
- 3.7309%

I assume the 4 basis point difference is due to the richness/cheapness spot vs ideal curve trade,
which is a highly liquid stratedgy in which desks express foreign rate differentials via FX Calendars 

Robert Nikolas Daniel
