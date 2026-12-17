# Reproducibility and Provenance

## Campaign identity

- Campaign: `trk-val-e2e-bf4979a0`
- Git pin recorded by campaign: `bf4979a0`
- Recorded branch: `feature/v2.4.0.3.1`
- RW range: `RW001`–`RW100`

## Minimum independent checks

An independent review of the released corpus should be able to verify:
1. exactly 100 expected RW artifacts are present;
2. identifiers RW001–RW100 are complete and unique;
3. each JSON artifact parses;
4. governance decisions total 100 PASS / 0 FIX / 0 STOP for this campaign;
5. all 100 runs are recorded as closed;
6. campaign progress records completion with no next test;
7. any published metric can be traced back to specific source artifacts.

## Integrity rule

Derived summaries are convenience artifacts. Raw released evidence remains authoritative for campaign observations. If a derived metric conflicts with source evidence, the source evidence wins and the derived artifact must be corrected.
