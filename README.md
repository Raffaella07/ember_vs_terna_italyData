# Italy's monthly electricity data: Ember vs Terna (2023–2024)

Against Terna's final statistics, Ember's monthly electricity data for Italy agree within about 1% for solar, wind, hydro (2024), geothermal and net imports. One real gap remains: fossil generation is 6–7% lower in Ember, so total generation is about 4% lower and the renewable share about 2 percentage points higher. Several other apparent differences, including a 14% bioenergy gap, turned out to come from comparing against Terna's provisional data.

![Ember / Terna final, monthly ratio](figures/ratio_ember_terna.png)

## What explains each difference

| Difference (vs Terna as first published) | Cause | Status |
| --- | --- | --- |
| Bioenergy 2024: +14% | Terna revision (+2.5 TWh) | Explained: −4% vs final |
| Solar 2024: −1.1% | Terna revision (−0.67 TWh) | Explained: +0.7% vs final |
| Hydro 2024: +0.8% | Terna revision (+0.40 TWh) | Explained: 0.0% vs final |
| Demand: about −3% | Different definition | Explained |
| Fossil: −6.1% / −6.7% | Thermal coverage of ENTSO-E data | Partly explained |
| Hydro 2023: −3.3% | Unknown | Open, small |

- **Revisions.** Terna's 2024 monthly data were provisional; the final data in the December 2025 report remove the bioenergy, solar and hydro differences.
- **Demand.** Ember computes demand as generation + net imports; Terna also subtracts pumping and storage charging (2.2–2.3 TWh a year). The gap is reproduced to within 0.05 TWh.
- **Fossil.** Ember's Italian monthly series is built mainly from ENTSO-E. The gap is about 40% of self-producers' thermal output (21.6 and 21.4 TWh), so "all self-producers missing" is rejected; partial coverage, equivalent to about 1 GW running all year, remains the leading hypothesis. Settling it needs ENTSO-E unit-level data.
- **Hydro 2023.** Not a revision (2023 data are final); possibly coverage of small hydro. 1.3 TWh.

![Bioenergy: provisional vs final](figures/bioenergy_revision.png)

**Practical consequence.** Ember's monthly renewable share for Italy is 46.0% in 2023 and 51.7% in 2024, against 44.2% and 49.7% from Terna's final data on the same definitions. If the missing fossil output has the emission factor of the rest of the fleet, Italy's 2024 power-sector emissions are understated by about 5 MtCO2e (around 7%); carbon intensity by about 2%. For shares, absolute TWh and emissions, use the reconciled series below.

**Lesson.** Comparing against provisional data produced a false 14% bioenergy discrepancy. Any check against an official source should record which vintage of that source it uses.

**Side finding.** In Terna's December 2025 report, the provisional 2025 biomass values repeat the final 2024 values month by month (total 15,699 GWh in both years). They are a placeholder, not measurements.

## Reconciled series

`data/italy_monthly_reconciled_2023_2024.csv`: for every month of 2023–2024 and every Ember category, Terna's final value on Ember's definitions next to Ember's value, the difference, the ratio, and the source of each Terna number.

## Data

- `data/ember_monthly.csv`: Ember, *Monthly Electricity Data*, downloaded December 2026 (CC BY 4.0).
- `data/terna_monthly_2023_2024.csv`: Terna, *Rapporto Mensile sul Sistema Elettrico, Dicembre 2024*, p. 10. 2023 final, 2024 provisional.
- `data/terna_monthly_2024_final.csv`: Terna, *Rapporto Mensile sul Sistema Elettrico, Dicembre 2025*, p. 10. 2024 final.
- `data/terna_annual_final_2023_2024.csv`: Terna, *Dati statistici sull'energia elettrica in Italia 2024, Produzione*, Tables 25, 30, 34 and 35.

The Terna files are transcribed by hand from PDF. The notebook checks each against Terna's own totals and balance identities (all gaps within 3 GWh of rounding), and checks the final 2024 monthly data against the annual statistics (agreement to 0.01 TWh).

## Method

`italy_ember_vs_terna.ipynb`: transcription checks, category mapping, first comparison, four tests (revisions, thermal coverage, bioenergy definitions, demand definition), reconciled series, conclusions.

| Ember category | Terna |
| --- | --- |
| Solar | Fotovoltaica |
| Wind | Eolica |
| Hydro | Idrico rinnovabile (pumped storage excluded) |
| Bioenergy | Termica, di cui biomasse |
| Other renewables | Geotermica |
| Coal | Termica, di cui carbone |
| Fossil | Termica − biomasse |
| Total generation | Produzione totale netta |
| Net imports | Saldo estero |
| Demand | Richiesta di energia elettrica (Terna); generation + net imports (Ember) |

## How to run

```
pip install -r requirements.txt
jupyter notebook italy_ember_vs_terna.ipynb
```

Run the notebook top to bottom. It reads the files in `data/`, writes the reconciled series to `data/` and the figures to `figures/`.

## How this was made

The code was written with an AI coding assistant (Claude Code). I chose the sources, defined the questions and the tests, and checked every number against the original Terna and Ember tables. The checks changed the conclusions: a first version, based on Terna's provisional data, reported a 14% bioenergy discrepancy that disappeared against final data.

## Next step

Download ENTSO-E's *Actual Generation per Production Type* and *per Generation Unit* for Italy, to identify which thermal output is missing and close the fossil gap.

