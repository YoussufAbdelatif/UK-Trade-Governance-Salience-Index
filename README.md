# UK Trade Governance Salience Index (TGSI)

This repository provides two quarterly measures of trade-governance terminology in speeches by Conservative and Labour MPs in the UK House of Commons, covering **1997Q1–2019Q4** (92 observations).

## Data

`UK_Trade_Governance_Salience_Index.csv` has three columns:

- `quarter`: calendar quarter (YYYYQn).
- `tgsi_baseline`: quarterly mean density of restriction-related terms minus quarterly mean density of arrangement-related terms, in matches per 1,000 speech words.
- `tgsi_normalized`: (restriction-related density − arrangement-related density) / (restriction-related density + arrangement-related density), ranging from −1 to 1 when the denominator is positive.

Higher values indicate more restriction-related *terminology relative to arrangement-related terminology*, not support for trade restrictions. The index measures **salience, not policy stance**.

Both index series are supplied in original units, **not standardized** for macroeconomic estimation. The sample is limited to speeches by Conservative and Labour MPs, so the indices do not describe all parties in Parliament.

## Source and citation

Constructed from the UK House of Commons component of ParlSpeech V2 (Rauh and Schwalbach, 2020). Cite the accompanying paper, *Trade-Governance Salience in the UK Parliament and the Macroeconomy*, and the underlying ParlSpeech V2 corpus when using this data. Add final publication details when available.

## Reproducibility scope

This release provides the two constructed quarterly index series only. It does not include the underlying parliamentary speech corpus or a full replication package for the paper's macroeconomic estimates.
