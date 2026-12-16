# Speciation Live

Interactive aqueous speciation diagrams in the browser (in the spirit of HYDRA/MEDUSA, Spana and PHREEQC).
Pick elements and ligands from a periodic table, set totals, pH range, ionic strength and temperature,
and the page computes fraction and log-concentration diagrams from public thermodynamic databases.

## Run locally
    python -m http.server 8000
then open http://localhost:8000 (opening index.html directly from disk won't load the db/ files).

## Data
`db/*.json` are converted from the database files distributed with USGS PHREEQC
(https://github.com/usgs-coupled/phreeqc3/tree/master/database):
ThermoChimie (sit.dat; ANDRA, NWS, ONDRAF), LLNL (llnl.dat), MINTEQA2 v4 (minteq.v4.dat),
WATEQ4F (wateq4f.dat) and phreeqc.dat.
In(III) hydrolysis (InOH2+, In(OH)2+, In(OH)3, In(OH)4-, In(OH)3(s)) is added on top of every database from
Baes & Mesmer (1976), The Hydrolysis of Cations (Wiley), as tabulated in the Wikipedia hydrolysis-constant
compilation. Further complexes:
- In(III) chloride (InCl+2..InCl4-) and sulfate (InSO4+..In(SO4)3-3): S. A. Ukhov (2019), Fine Chem. Technol.
  14(3), 5-32, SIT re-evaluation at I = 0.
- In(III), Zn(II) and Al(III) acetylacetonates and the acac pKa (8.99): IUPAC critical evaluation, Pure Appl. Chem.
  54, 2557 (1982). In(acac)3 is at I = 0.1 M; the others at I = 0.
- In(III)-NTA (In(Nta), In(Nta)2-3; 0.1 M) and NTA protonation (I = 0): G. Anderegg (1982), Pure Appl. Chem. 54, 2693.
- In(III) glycolate and lactate (1:1, 1:2; provisional, 0.2 M) and their pKa (I = 0): R. Portanova et al. (2003),
  Pure Appl. Chem. 75, 495.
- Ga(III): hydrolysis and GaO(OH)(s) from Brown & Ekberg (2016), Hydrolysis of Metal Ions (I = 0); Ga(OH)3(am) from
  NIST SRD 46; Ga-acac (IUPAC 1982), Ga-NTA (Anderegg 1982, 0.1 M) and Ga-glycolate (Portanova 2003, 0.2 M).
- In(III) EDTA (log K 24.95, InH(Edta) derived), oxalate (beta3 14.7 only) and acetate (K1-K3, 2 M NaClO4): D. G. Tuck (1983),
  Pure Appl. Chem. 55, 1477, Table 9 (0.1-2 M media, 20 C, NOT corrected to I = 0; oxalate and acetate are low confidence).
  Indium citrate is still absent (all published values rejected by the survey).
- A database's own reaction always wins over the supplement's copy of it (no duplicates).
- In(III) fluoride, bromide, iodide, thiocyanate and nitrate: D. G. Tuck (1983), Pure Appl. Chem. 55, 1477
  (recommended/tentative values only), measured in 0.5-4 M perchlorate, NOT corrected to I = 0.
See CHANGELOG.md for every change and the sources checked.
Both can be switched off under "Your data". Comments were stripped; species, reactions, log K, ΔH and
analytic T-expressions are kept as in the source files.

## Limits
Davies activities only, fixed oxidation states (no redox), equilibrium solids, molar ≈ molal.
Teaching tool: verify critical results with PHREEQC.
