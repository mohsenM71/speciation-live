# Changelog: built-in data supplement

All constants live in the `SUPP` block in `index.html` (PHREEQC syntax), merged on top of every bundled database.

## 2026-12-07 (daily update #1)
### Added
- InCl2+ (log beta2 5.236), InCl3 (5.488), InCl4- (4.42): Ukhov 2019, Table 3, I = 0, 25 C.
- In(Acac)2+ (log beta2 15.1 +/- 0.3, I = 0) and In(Acac)3 (log beta3 18.5 +/- 0.2, I = 0.1 M): IUPAC 1982, Table 37, tentative.
- ZnAcac+ (5.03 +/- 0.05), Zn(Acac)2 (8.8 +/- 0.1): IUPAC 1982, Table 32, recommended, I = 0, 25 C.
- AlAcac+2 (8.6 +/- 0.2), Al(Acac)2+ (16.5 +/- 0.3), Al(Acac)3 (22.3 +/- 0.4): IUPAC 1982, Table 35, tentative, I = 0.
### Replaced (better source: more recent re-evaluation and/or I = 0)
- InCl+2: 2.41 (Tuck 1983, 0.5-0.69 M HClO4) -> 3.35 +/- 0.29 (Ukhov 2019, I = 0).
- InSO4+ / In(SO4)2- / In(SO4)3-3: 1.78 / 2.53 / 2.93 (Tuck 1983, 1 M NaClO4) -> 3.890 / 5.620 / 4.74 (Ukhov 2019, I = 0, 20 C).
- InAcac+2: 8.20 (Tuck 1983, 0-0.5 M NaClO4) -> 8.0 +/- 0.2 (IUPAC 1982, I = 0).
### Considered, not applied
- Ukhov 2019 hydrolysis at I = 0 (InOH+2 -3.447, In(OH)2+ -6.877, In(OH)3 -12.47) differs from Baes & Mesmer
  (-4.00, -7.82, -12.4) and Brown & Ekberg (In(OH)2+ -9.16). Kept Baes & Mesmer for now; the three sources
  disagree strongly on In(OH)2+. Needs a decision (Mohsen).
- Ukhov 2019 polynuclear In2(OH)2+4 (-5.172) and In4(OH)6+6 (-14.921): not added, to avoid mixing a polynuclear
  set from one evaluation with mononuclear constants from another. Revisit together with the hydrolysis decision.
- Ukhov 2019 InCl5-2, InCl6-3, In2Cl5+, InOHCl+, In2OHCl4+: rated approximate by the author, or the reaction is unclear; skipped.
- Ukhov 2019 In(OH)3(s) solubility (lg Ksp 35.5 +/- 0.4): sign/derivation unclear in the text; skipped.
- IUPAC 1982 acac: Ga (would need Ga hydrolysis, missing from most bundled databases), Fe(III) (I = 0.1 only),
  Zr/Hf/Ti (single sources, flagged by the evaluators as unreliable): skipped.
### Fixed
- The example text in the "Custom reactions" box had accidentally picked up a copy of the supplement; restored a short format example.

## Sources checked (skip on later runs unless a newer edition exists)
- Tuck (1983) Pure Appl. Chem. 55, 1477: IUPAC indium survey. Used r/t values; carboxylate, EDTA and higher-chloride tables garbled in the scan.
- IUPAC (1982) Pure Appl. Chem. 54, 2557: acetylacetone and its metal chelates. Used for In, Zn, Al, pKa. No Sn, Sb or Bi data.
- Ukhov (2019) Fine Chem. Technol. 14(3), 5-32 (core.ac.uk/download/288301747.pdf): In chloride, sulfate, hydrolysis at I = 0.
- Baes & Mesmer (1976), via the Wikipedia 'Hydrolysis constant' table: In hydrolysis.
- Ferguson, Dobud & Tuck (1968) J. Chem. Soc. A: In nitrate (same values as Tuck 1983).
- Ashworth & Frisch (2017) J. Solution Chem.: abstract only (paywalled), no numbers.

## Still to look for
1. In(III): carboxylates (acetate, oxalate, citrate, lactate, glycolate), EDTA/NTA, In2O3(s)/In(OH)3(s) solubility at I = 0,
   decision on the hydrolysis set (Baes & Mesmer vs Brown & Ekberg 2016 vs Ukhov 2019), In(acac)3 at I = 0.
2. Sn(II)/Sn(IV): acac complexes (none in IUPAC 1982), carboxylates beyond ThermoChimie (NEA-TDB Tin volume, Gamsjager et al. 2012; Cigala et al. 2012).
3. Zr, Hf, Ga, Sb, Bi, Ti: reliable acac/carboxylate/chloride constants (Ga only together with Ga hydrolysis).
