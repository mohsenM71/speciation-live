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
WATEQ4F (wateq4f.dat) and phreeqc.dat. Comments were stripped; species, reactions, log K, ΔH and
analytic T-expressions are kept as in the source files.

## Limits
Davies activities only, fixed oxidation states (no redox), equilibrium solids, molar ≈ molal.
Teaching tool: verify critical results with PHREEQC.
