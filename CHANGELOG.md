# Changelog: built-in data supplement

All constants live in the `SUPP` block in `index.html` (PHREEQC syntax), merged on top of every bundled database.

## 2026-12-16 (weekly review; first one; applied after the user replied "approve, apply all changes" in chat)
Proposal files: claude/proposals/2026-12-16.md and 2026-12-16-addendum.md. Sources: Tuck (1983) and Anderegg et al. (2005), both read in full text from PDFs the user uploaded.
### Added (all from Tuck 1983, Table 9; 20 C; NOT corrected to I = 0)
- In(Edta)-: log K 24.95 (0.1 M KNO3, tentative; Tuck's rating of Anderegg's critical review, ref 78A). InH(Edta): 26.45 (= 24.95 + pK[InHL] 1.5, derived).
- In(Ox)3-3: log beta3 14.7 +/- 0.1 (0.1 M KClO4, solvent extraction, ref 63S, tentative; LOW confidence).
- InAcetate+2 / In(Acetate)2+ / In(Acetate)3: log beta 3.50 / 5.95 / 7.90 (2 M NaClO4, Sunden 1953, ref 53S; LOW confidence; K4+ unreadable, not added).
### Supersedes earlier notes
- The 2026-12-09 entries "In-EDTA: only a secondary quote" and "In oxalate: not added" are replaced by the above.
### Considered, not applied
- In-DTPA 29.3 +/- 0.5, In-NOTA 26.2, In-TTHA 26.9, In-DOTA 21.89 (Anderegg 2005, 0.1 M, 25 C): the bundled databases have no DTPA/NOTA/TTHA/DOTA ligands. Add only together with the ligand's protonation constants.
- In-EDTA alternative 24.37 (0.1 M NaClO4): kept 24.95 as the main value; the alternative is a different medium, not a second species.
- In citrate: every published value rejected by Tuck. Still absent.
- In oxalate K1 5.30 / K2 5.22 (66H, 1 M NaClO4): doubtful; only the tentative beta3 was used.
### Not checked
- The edited page was not opened in a browser; the new lines follow the same syntax as existing entries. Component names used: Edta-4, Ox-2, Acetate- (ThermoChimie and MINTEQ v4 names). Databases without these names get them as new components.
### Sources checked
- Tuck (1983) Pure Appl. Chem. 55, 1477: now read in full from the uploaded PDF (EDTA, acetate, oxalate, citrate sections).
- Anderegg et al. (2005) Pure Appl. Chem. 77, 1445: read for In (DTPA, TTHA, NOTA, DOTA); no EDTA, citrate, oxalate or acetate.
- No new database release found (PHREEQC 3.8.6, 7 Jan 2025; sit.dat = ThermoChimie v12a). ThermoChimie site not yet read.

## 2026-12-14 (daily update #3)
### Added
- Ga(III) master species and hydrolysis: GaOH+2 -2.74, Ga(OH)2+ -7.0, Ga(OH)3 -11.96, Ga(OH)4- -15.52 (Brown & Ekberg 2016, I = 0, 25 C,
  via the Wikipedia 'Hydrolysis constant' table). Brown & Ekberg chosen over Baes & Mesmer 1976 and NIST46 as the most recent evaluation.
- GaOOH(s): log K 1.49 (B&E 2016 log Ksp -40.51 with OH-; -40.51 + 3 x 14.00). Ga(OH)3(am): log K 5.0 (NIST46 -37.0 + 42.00).
- GaAcac+2 9.4, Ga(Acac)2+ 17.75, Ga(Acac)3 23.65: IUPAC 1982 acac evaluation, tentative, 30 C, I -> 0 (ref. 55Ia).
- Ga(Nta) 13.7: Anderegg 1982, tentative, 0.1 M KNO3, 20 C.
- GaGlycolate+2 3.39, Ga(Glycolate)2+ 6.53, Ga(Glycolate)3 9.20: Portanova et al. 2003, provisional, 0.2 M NaClO4, 25 C (ref. 76AM).
  (These Ga complexes were found on 2026-12-07/08 but held back until Ga hydrolysis was available.)
### Not changed
- LLNL already lists Ga+3 as a bare ion; per the no-duplicate rule its own entry is kept and only the missing species are added.

## 2026-12-09 to 2026-12-13
- No data added. 12-09: nothing usable found (see sources below). 12-10 to 12-13: web lookups paused while waiting for approval.

## 2026-12-08 (daily update #2)
### Added
- In(Nta) (log K1 16.9) and In(Nta)2-3 (log beta2 24.3 = 16.9 + 7.4): Anderegg 1982 (IUPAC NTA survey), Table 2.19, tentative,
  0.1 M KNO3, 20 C.
- NTA protonation H(Nta)-2 / H2(Nta)- / H3(Nta): beta 10.334 / 13.274 / 14.924 (K1 10.334, K2 2.940, K3 1.650), Anderegg 1982,
  I = 0, 20 C, tentative. Only used where a database has no NTA of its own (ThermoChimie and MINTEQ keep theirs: 10.28 / 13.2 / 15.33).
- Glycolate and lactate ligands: HGlycolate pKa 3.83, HLactate pKa 3.86 (Portanova et al. 2003, recommended, I = 0, 25 C).
- InGlycolate+2 2.91, In(Glycolate)2+ 5.44; InLactate+2 3.14, In(Lactate)2+ 5.74: Portanova et al. 2003, Tables 5-6, provisional,
  0.2 M NaClO4, 25 C (ref. 73SM). Higher complexes (beta3, beta4) exist only at 2 M NaClO4; not added.
### Changed (app)
- Merge rule: the supplement no longer overrides or duplicates a reaction the selected database already has (database wins).
  Custom reactions typed by the user still override everything.
### Considered, not applied
- Anderegg 1982: In-NTA log K1 = 14.88 (ion exchange, 63R): not in the selected list, medium garbled.
- Anderegg 1982 / Portanova 2003: Ga-NTA, Ga-glycolate (need Ga hydrolysis), Zn/Al NTA, glycolate and lactate (several media,
  no single selected set; lower priority).
- Portanova 2003: no Sn(II)/Sn(IV) or Bi complexes (Sn lactate rejected by the evaluators).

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
- Anderegg (1982) Pure Appl. Chem. 54, 2693: IUPAC NTA survey. Used In-NTA and NTA protonation. The selected-constants list at the end was not readable.
- Portanova et al. (2003) Pure Appl. Chem. 75, 495: alpha-hydroxycarboxylic acids, Part II. Used In glycolate and lactate.
- Anderegg et al. (2005) Pure Appl. Chem. 77, 1445: complexones (IDA, MIDA, DTPA...). Not EDTA; not yet read for In.
- In-EDTA (2026-12-09): only a secondary quote (log K 24.9 in a table of an Inorg. Chem. In/Ga bis(aminoethanethiol) paper, no medium
  or rating). Anderegg (1977) IUPAC EDTA survey is a book, not online. Not added.
- In oxalate (2026-12-09): Tuck (1983) says the constants 'lack any certainty'. Not added.
- Cigala et al. (2013) Monatsh. Chem. 144, 761 (Sn(II) tartrate, malate, citrate): paywalled, numbers not readable.
- Sn(II)-acac (2026-12-09): no aqueous formation constants found; IUPAC 1982 acac evaluation has none.
- Already in bundled databases (not duplicated): ThermoChimie Sn(II) citrate, EDTA, NTA, oxalate; MINTEQ v4 Sn(II) acetate (1:1-1:3), EDTA.
- Wikipedia 'Hydrolysis constant' table (B&M 1976 / NIST46 / B&E 2016 columns): used for Ga hydrolysis.

## Still to look for
1. In(III): EDTA (open tabulation naming Anderegg 1977 or NIST46), acetate/citrate (newer primary papers), In2O3(s)/In(OH)3(s)
   solubility at I = 0, decision on the In hydrolysis set (Baes & Mesmer vs Brown & Ekberg 2016 vs Ukhov 2019), In(acac)3 at I = 0.
2. Sn(II)/Sn(IV): malonate/succinate/adipate (Cigala/Sammartano group, I = 0.15 M NaNO3; open-access copy?), Sn(IV) hydrolysis/organics
   beyond ThermoChimie.
3. Zr, Hf, Sb, Bi, Ti: hydrolysis (Brown & Ekberg / Wikipedia table) first, then acac/carboxylate/chloride constants;
   Zn and Al glycolate/lactate/NTA if a consistent set exists; Ga lactate/citrate/EDTA.
