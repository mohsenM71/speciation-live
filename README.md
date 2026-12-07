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
compilation. Further In(III) complexes are added from D. G. Tuck (1983), Critical survey of stability
constants of complexes of indium, Pure Appl. Chem. 55, 1477 (only values rated recommended or tentative):
F- (InF+2..InF4-), Cl- (InCl+2), Br- (InBr+2, InBr2+), I- (InI+2), SCN- (InSCN+2), SO4-2 (InSO4+..In(SO4)3-3),
NO3- (InNO3+2, In(NO3)2+) and acac- (InAcac+2; acac pKa 8.99 from IUPAC, Pure Appl. Chem. 54, 2557, 1982).
These were measured in 0.5-4 M perchlorate media and are NOT corrected to I = 0.
Both can be switched off under "Your data". Comments were stripped; species, reactions, log K, ΔH and
analytic T-expressions are kept as in the source files.

## Limits
Davies activities only, fixed oxidation states (no redox), equilibrium solids, molar ≈ molal.
Teaching tool: verify critical results with PHREEQC.
