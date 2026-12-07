# Step 05: Demand for buildings without meters

**Question this step answers:** most buildings near a roof have no meter data we can see. How much power does each one use, hour by hour?

Today the answer is a **rule-based estimate**, not an AI model. It is what the guests' use in steps 07-08 is made of, so it matters a lot.

| File | What it does | Type |
|---|---|---|
| `baseline_profiles.py` | Yearly kWh from Catastro (dwellings, floor area, use) times a typical kWh per home or per m², spread over 8,760 hours with a day shape for homes, shops, offices and schools. Every number is marked ASSUMPTION | Formula (rules) |
| `bcn_data.py` | Reads real time-band, weekend and month patterns from Open Data BCN (postal code × sector × 6-hour band) and reshapes the baseline to follow them | Statistics from real data |

```
python -m step05_forecast_demand.bcn_data --site poblenou_quatre_cantons
```

| `train_profile_model.py` | **New (not yet run on real data).** Learns from real Spanish meters, by building type: (1) average kWh per day by month and weekday/weekend, (2) share of the day's use in each hour by season and weekday/weekend, (3) a gradient-boosting model of daily kWh (type, contracted power, month, weekday) tested on customers it never saw, against the plain averages | **Machine learning** + statistics |

```
python -m step05_forecast_demand.train_profile_model --metadata data\goiener\metadata.csv --series-dir data\goiener\imp-in --out data\models\demand_profile --max-series 3000
```

It needs the GoiEner data (download steps are in the script's header). The script passed its offline tests on made-up meters, but the real column names were not checked, so the first run may stop with a message telling you which name to fix.

| `barcelona_pseudo_demand.py` | **New (2 Dec 2026).** A year of hourly kWh for a few hundred "pseudo" members: real GoiEner meters moved onto the 2025 calendar and reshaped so that homes and non-homes together follow Barcelona's real 2025 use day by day and per 6-hour band. See "Barcelona pseudo demand" below | Statistics from real data |

```
python -m step05_forecast_demand.barcelona_pseudo_demand --out data\pseudo_demand_bcn_2025
```

### Datasets we looked at (read 15 Nov 2026)

| Dataset | What it holds | Fit |
|---|---|---|
| **GoiEner** [Zenodo 10.5281/zenodo.7362094; Scientific Data 2024] | Hourly kWh of 25,559 Spanish supply points, Nov 2014 to Jun 2022, with a CNAE activity code and contracted power each. Households dominate; public administration, transport, retail, hospitality have 300+ series each; some offices and industry. Basque Country 72.5%, Navarre 13.8%, Madrid 4.4%. CC BY 4.0 per the paper (the record text says CC BY-SA) | **Best open choice, used by the script.** Not Barcelona, and few offices or schools |
| **Open Data BCN, electricity by postal code, sector and time slot** [opendata-ajuntament.barcelona.cat/data/dataset/consum-electricitat-bcn] | Datadis data for the city, per day, postal code, economic sector and time slot (MWh), CC BY 4.0, updated monthly | Real Barcelona day shape by sector; already used in `bcn_data.py`. Aggregates, so no per-building model |
| **Madrid municipal buildings, monthly** [datos.madrid.es, 'Consumo de energía en edificios municipales. Datos mensuales'] | Monthly kWh (and gas) per building and sensor since 2020; types: administrative, cultural, sports, schools, social, health, safety; with coordinates | Yearly totals and seasons for schools, offices and fire stations; **monthly only, no hours**. Licence and file format not read. Not yet used |
| **Building Data Genome 2** [Zenodo 3887306; CC BY 4.0] | Hourly 2016-2017, 3,053 meters in 1,636 non-residential buildings on 19 sites in North America and Europe | Many building types, hourly, but we could not confirm any site in Spain. Not yet used |

Madrid was asked for by name. Its data is monthly, so it helps the daily and seasonal averages for schools and offices but not the time of day. For time of day we need GoiEner or the Barcelona time-slot data.

## What this step is good and bad at

- Good: the day shape (offices busy in office hours, homes in the evening) is right in kind.
- Bad: the yearly total of a building can be off by a factor of two. For CEP9 the first estimate for Can Felipa was 1.17 GWh a year; the measured 2018 average of Barcelona's civic centres is 85,100 kWh [Consums Energètics Edificis 2008-2018]. That is why the CEP9 case now takes yearly totals from the measured averages and only the day shape from here.

## How to improve it

1. **Yearly totals from measured averages by building type** (done for CEP9: institut 108,700, school 81,700, civic centre 85,100, fire station 172,800 kWh [Consums Energètics Edificis 2008-2018]). Do the same for shops, offices and hotels if the city publishes them.
2. **Day shapes from real hourly data.** The GoiEner dataset has hourly use of 25,559 Spanish supply points, some of them offices, shops and public buildings [GoiEner, Scientific Data 2024]. Averaging them by activity gives real Spanish day, week and season shapes to replace our invented ones. Building Data Genome 2 (1,636 non-residential buildings) can do the same for schools and offices, with the caution that it is not Spanish.
3. **A trained model** (gradient boosting on hour, weekday, month, temperature, use, floor area) only once we have real meter data from Barcelona. Test it on held-out buildings and report the error against the baseline. Do not claim accuracy on Barcelona buildings from other cities' data.
4. **Ask for meters** of the actual guests (Datadis with their consent; CEP9 members through the energy community).

The questions for the team are in the pipeline README ("Open questions").

## Result of the first training run (15 Nov 2026, 2,960 GoiEner supply points)

Run on Breno's laptop; tables are saved in `examples/demand_model/` (`daily_averages.csv`, `hourly_shape.csv`, `report.json`).

- **Model vs plain averages**, on 592 customers never seen in training: 27.05 vs 46.37 kWh a day (office 12.5 vs 26.3, education 35.1 vs 65.6, households 4.8 vs 5.9). Most of the gain comes from the model knowing contracted power, which our buildings do not have, so it is **not wired in**; only the two tables are.
- **Our rule-of-thumb shapes vs the real ones** (weekday, share of the day's use):

| Type | 10:00-16:00, our rule | 10:00-16:00, real | Night 0:00-6:00, our rule | Night, real |
|---|---|---|---|---|
| Office | 50% | 32-38% | 7% | 15-19% |
| School (education) | 47-56% | 32-40% | 7-12% | 13-20% |
| Shop (retail) | 44% | 33-37% | 9% | 14-17% |
| Home | 27% | 26-27% | 15% | 20-26% |

  So the real buildings use less in the middle of the day and more at night than we assumed. Weekend use is about 40-55% of a weekday for schools, offices and shops (median kWh per day), more than our rule gives. Caution: GoiEner's non-household supply points are mostly small businesses, so a big school may be less flat than these shapes.
- **Switch:** set `DEMAND_MODEL_DIR=examples/demand_model` (PowerShell: `$env:DEMAND_MODEL_DIR="examples/demand_model"`) and `profile_shapes` uses these tables (`learned_shapes()` in `baseline_profiles.py`) for every guest and for a proxy host. Default is still our rule.
- **Effect on CEP9** (guests only; the host's own use is read from step 04's file): wired, 98.6% -> 99.9% of the solar used; legal, 93.9% -> 96.9%. Money moves by under 2% for the owner. The conclusion that the four members absorb almost all of the roof does not depend on which shapes we use.

## Barcelona pseudo demand (`barcelona_pseudo_demand.py`, 2 Dec 2026)

**What it is for:** the energy-sharing step needs the hourly demand of each member to set against the roof's hourly solar. We have no Barcelona meters for single buildings, so we take real hourly meters from northern Spain (GoiEner) and bend them, as a group, to follow what Barcelona really used in 2025.

### What we checked first (2 Dec 2026)

| Fact | Number | How to check it |
|---|---|---|
| Years in Open Data BCN `consum-electricitat-bcn` | 2019 to 2025, one CSV per year | Dataset page [opendata-ajuntament.barcelona.cat/data/dataset/consum-electricitat-bcn], resources list |
| 2025 coverage | 1 Jan to **30 Nov 2025** (333 days; 19 Aug missing). **December 2025 is not published yet** | Open `2025_consum_electricitat_BCN.csv`, look at the `Data` column |
| Columns | `Any, Data, Codi_Postal, Sector_Economic, Tram_Horari, Valor`; sectors Residencial, Serveis, Indústria, No especificat; bands 00-06, 06-12, 12-18, 18-24 h and "No consta"; 42 postal codes | Same file |
| **Unit is kWh, not MWh** (the title says MWh) | 2024 file sums to 5,998,510,712 → 6.0 TWh for the city. In MWh it would be 6,000 TWh, about 24 times Spain's whole yearly demand (about 250 TWh) | Sum the `Valor` column of `2024_consum_electricitat_bcn.csv` |
| City 2024 by sector | Residencial 2,092 GWh, Serveis 3,530 GWh, Indústria 376 GWh | Same file, sum by `Sector_Economic` |

**Data problems found in 2025 (city total, GWh per day; a normal day is 14-20):** 9 Jan 34 (counted twice), 3 Apr 9, 28 Apr 9 (the Iberian blackout, a real event), 26 Jun 0, 30 Aug 0, 7 Sep 0; and **homes 7-20 Aug at about 1 GWh/day instead of 5-6** (a gap in the data, not a real drop: services did not drop). From **late September 2025 (24 Sep, per Daria's cleaning notes in Sindhuja's repo) about 2.5 GWh/day moved from Serveis to Indústria** (Indústria 1.0 → 3.5 GWh/day, Serveis 9.6 → 7.3, their sum stays about 10.8), which looks like meters being re-labelled. In **Poblenou (08005 + 08018)** homes fall from about 300-400 MWh/day to about 200 MWh/day from July 2025 on, while 2024 has no such fall; we read this as lost meter coverage, not real use.

So: (1) we join Serveis + Indústria + No especificat into one "non-homes" group (their sum is stable), (2) we clean bad days, (3) the **default target is the whole city**, because the two Poblenou postcodes lose coverage in the second half of 2025. `--postal 08005 08018` still works for a Poblenou-only version.

**GoiEner files on the laptop are the lockdown period.** The Zenodo record has three cleaned sets: `imp-pre` (before 1 Mar 2020), `imp-in` (1 Mar 2020 to 30 May 2021, COVID) and `imp-post` (after) [Zenodo 7362094, record description]. Our `data\goiener\imp-in` is the COVID one: every file we opened runs 2020-03-01 to 2021-05-31. That is also what the 15 Nov training run used, so those tables describe lockdown-time habits. **Use `imp-post` (508 MB)** for this dataset: it is after COVID and after the 2.0TD tariff of 1 June 2021, like Barcelona in 2025.

**GoiEner times are local clock time, not UTC.** The 02:00 hour of 28 Mar 2021 (clock change, does not exist in Spain) is marked `imputed` in all 43 files we opened. `train_profile_model.py` read them as UTC, which moved every hour 1-2 h late; fixed on 2 Dec 2026. The tables in `examples/demand_model/` were made before the fix (and from `imp-in`), so they should be made again.

### Method

1. **Barcelona targets.** Daily kWh per group (homes / non-homes) and per 6-hour band, summed over the chosen postal codes. "No consta" rows (0.03% of 2025 kWh) are spread over the bands in proportion. A day is **bad** if its total is below 70% or above 140% of the median of days of the same type (working day, Saturday, Sunday or holiday) within 28 days (ASSUMPTION). Bad and missing days get the mean of the 4 nearest good days of the same type. **December 2025** (not published) = the December 2024 day of the same type nearest in day of month, times the November 2025 / November 2024 ratio of that group (ASSUMPTION). Holidays: Barcelona 2025 calendar [betevé, "Calendari laboral 2025 a Catalunya i Barcelona"]: 1 and 6 Jan, 18 and 21 Apr, 1 May, 9 Jun (local), 24 Jun, 15 Aug, 11 Sep, 24 Sep (local), 1 Nov, 6, 8, 25, 26 Dec.
2. **Members.** For each building type (CNAE groups as in `train_profile_model.py`), a random sample (seed 0): 200 households and 30 of each other type by default. Supply points with any self-consumption code are left out (ASSUMPTION: they have their own solar, so their meter shows only what is left after it). Each member uses the **latest 365 complete days** of its file.
   One-hour spikes are capped: any hour above 2 x the member's 99.9th percentile hour (about its 9th highest hour) is set to that value (ASSUMPTION: a bad reading). Added after the first real run, where single hours of about 10 x a normal peak in a few health/social meters made Can Felipa's peak 103.7 kWh against 9.7 kWh average. `members.csv` and `report.json` say how many hours and kWh were capped.
   Members that can't stand for a building are left out and replaced (ASSUMPTIONS, added after the first real run): under 300 kWh a year for a household or 1,000 kWh for others (one office meter had 1.52 kWh in a single hour, which became 3% of the office profile's year once scaled to 1 kWh), under 80% of hours above zero, or, for non-homes, under 10% of their kWh between 10:00 and 16:00 (night-only meters such as street lighting, which public administration CNAE 84 includes). `report.json` → `members_left_out` counts them by reason.
3. **Calendar.** Each 2025 day gets a source day of the same month and the same day type, in order (the 1st working day of March gets the 1st working day of March, and so on). In the source year only Spain's fixed national holidays count as holidays (ASSUMPTION: regional ones differ by province).
4. **Fit.** For each day and group we solve one smooth factor curve over the 24 hours (4 values at 03:00, 09:00, 15:00, 21:00, straight lines between them) so that the group's kWh in each 6-hour band equals Barcelona's, after scaling Barcelona's year down to the group's own yearly kWh. If the curve would go below 0.2 or above 5, that day uses one flat factor per band instead (exact, but with a small step at 06, 12 and 18 h). The **same curve multiplies every member** of the group, so each member keeps its own character (a school stays a school), while the group as a whole follows Barcelona. ASSUMPTION: the mix of building types in our sample stands in for Barcelona's unknown mix.
Default input is `data\goiener\imp-post` (the most recent, post-COVID set). If any member's data ends before 1 June 2021 the script prints a WARNING.
5. **Size.** Each member keeps about its own yearly kWh (the fit spreads it differently over the year). The file `barcelona_area_hourly_kwh.csv` scales the group sums to Barcelona's real kWh.

### Result of the first real run (2 Dec 2026, Breno's laptop, `imp-post`)

463 members: 200 households and 30 each of education, health/social, hospitality, industry, office, other, retail, transport/storage, plus 23 public administration (the first run had 470 before empty and night-only meters were left out; the band and month numbers below did not change). Every member's source year is between 31 May 2021 and 5 June 2022 (post-COVID, 2.0TD tariff). Each group matches Barcelona exactly per day and band (largest error about 1e-18), with smooth factor curves on all 365 days.

Share of the year's kWh per band, 00-06 / 06-12 / 12-18 / 18-24 (city run, `report.json`):

| Group | Barcelona 2025 | GoiEner before | After the fit |
|---|---|---|---|
| Homes | 16.4 / 25.3 / 29.9 / 28.4 | 19.8 / 22.9 / 26.6 / 30.7 | = Barcelona |
| Non-homes | 17.8 / 27.2 / 30.3 / 24.8 | 19.0 / 26.9 / 31.3 / 22.7 | = Barcelona |

Month shares of homes, Jan to Dec, %: Barcelona 9.8, 8.2, 8.8, 6.7, 6.9, 8.9, 9.7, 8.1, 7.3, 7.1, 7.9, 10.8 vs GoiEner before 10.6, 8.8, 8.7, 8.0, 7.5, 7.3, 7.4, 6.8, 7.5, 8.0, 9.4, 10.1. Barcelona homes have a second peak in June-July (air conditioning) that the Basque meters do not have.

Barcelona kWh in 2025 (Dec filled): homes 2,226,744,196, non-homes 3,915,761,125 (city). Days replaced or filled: homes 58 (31 December + 27 single days, incl. 7-20 Aug and the 28 Apr blackout), non-homes 37 (31 December + 6). December = December 2024 x 1.133 (homes) and x 1.027 (non-homes), the Nov 2025 / Nov 2024 change. The Poblenou run (08005 + 08018) gives almost the same band shares (homes 16.4 / 25.9 / 29.8 / 28.0).

Before / after for the profiles used by CEP9, compared with Sindhuja's `datasets/synthetic/cep9_goiener/hourly_typology_templates.csv` (made from our old `imp-in` tables, 1-2 h clock shift, no Barcelona fit). Share of the year per band 00-06 / 06-12 / 12-18 / 18-24, city run after leaving out empty and night-only meters (`examples/pseudo_demand_bcn_2025/profiles_per_1kwh_year.csv`):

| Profile | Sindhuja's (old) | New | Highest hour / average hour, new |
|---|---|---|---|
| Household | 22.8 / 18.3 / 29.3 / 29.5 | 15.0 / 24.8 / 31.1 / 29.0 | 2.6 |
| Education | 15.9 / 21.7 / 36.4 / 26.0 | 16.9 / 27.4 / 31.1 / 24.6 | 4.1 |
| Office | 18.3 / 21.0 / 34.5 / 26.2 | 16.4 / 26.7 / 32.7 / 24.2 | 3.0 |
| Hospitality | - | 20.3 / 21.6 / 27.6 / 30.4 | 3.2 |

Members used: 463 (public administration only 23 usable of 30). Left out, by reason: `report.json` → `members_left_out`. CEP9 base-case peaks (`cep9_size_cases_hourly_kwh.csv`): each school 51.4 kWh (16 Jan 11:00), Can Felipa 28.8 kWh (30 Jan 19:00), fire station 59.2 kWh (17 Dec 11:00, a filled December day), 30 homes 24.6 kWh (30 Jun 14:00). Before leaving out nearly empty meters, Can Felipa's peak was 103.7 kWh from one meter with 0.05 kWh a year.

Note: a type's profile is the mean of its members, each scaled to 1 kWh a year (a typical member), so its band split can differ a little from the group's kWh-weighted split above.

### Output files (in `--out`)

| File | What it holds |
|---|---|
| `members_hourly_kwh.csv` | 8,760 rows (2025, local clock time, every day 24 h), one column per member, kWh |
| `members.csv` | Per member: GoiEner id, type, CNAE, contracted kW, province, source dates, kWh/yr before and after |
| `profiles_per_1kwh_year.csv` | Per building type, the mean of its members, each scaled to 1 kWh a year. Multiply by a building's yearly kWh to get its hourly use |
| `barcelona_area_hourly_kwh.csv` | Homes and non-homes of the chosen area, hourly, summing to Barcelona's real 2025 kWh (Dec filled) |
| `barcelona_daily_targets.csv` | The daily band targets and, per day, `ok` or why it was replaced or filled |
| `report.json` | Band shares and month shares: Barcelona vs GoiEner before vs after; every replaced day |

### Checks you can do by hand

- `report.json` → `band_share_after` must equal `band_share_barcelona` (the fit is exact per day, so also per year), and `month_share_after` must equal `month_share_barcelona`.
- Sum `home_barcelona_kwh` in `barcelona_area_hourly_kwh.csv` = sum of `total` for group home in `barcelona_daily_targets.csv`.
- Each column of `profiles_per_1kwh_year.csv` sums to 1.

### What it is not

- Barcelona's **hour-by-hour** shape inside each 6-hour band is not published; inside a band the shape comes from the GoiEner meters (smoothed by the factor curve). This is the weakest part.
- It is not a measured Barcelona building. Use it for members we have no meter for, and say so.
- REE's standard 2.0TD profiles (the fallback the team mentioned) are not used: the Barcelona data already gives the real time bands. They could be added as a cross-check of the within-band hours.
- The 2025 test run in the cloud used 43 sample files from `imp-in` and made-up Barcelona rows (the cloud cannot reach Open Data BCN); it showed the fit works (bands and months match exactly, 365 of 365 days with smooth curves for homes). The real numbers come from the laptop run.

### Run it on the laptop (PowerShell, from `pipeline\`, venv active). Takes a few minutes, not hours.

```
Invoke-WebRequest -Uri "https://zenodo.org/records/7362094/files/imp-post.tzst?download=1" -OutFile "data\goiener\imp-post.tzst"
mkdir data\goiener\imp-post
tar -xf data\goiener\imp-post.tzst -C data\goiener\imp-post
python -m step05_forecast_demand.barcelona_pseudo_demand --out data\pseudo_demand_bcn_2025
```

CEP9 members with low / base / high sizes (0.75 / 1 / 1.25 x the yearly kWh in `examples\cep9_size_cases_input.csv`, a size sensitivity, not a statistical range):

```
python -m step05_forecast_demand.barcelona_pseudo_demand --out data\pseudo_demand_bcn_2025 --size-cases examples\cep9_size_cases_input.csv data\pseudo_demand_bcn_2025\cep9_size_cases_hourly_kwh.csv
```

Poblenou-only version (weaker, see the coverage problem above):

```
python -m step05_forecast_demand.barcelona_pseudo_demand --metadata data\goiener\metadata.csv --series-dir data\goiener\imp-post --out data\pseudo_demand_poblenou_2025 --postal 08005 08018
```

### Files in the team data contract (`--export-contract`, added 2 Dec 2026)

The group repo's `docs/DEMAND_DATA_CONTRACT.md` (Breno-Pipeline, 55d0a39) sets one long CSV format that steps 04 and 07 read with `--dataset`. `--export-contract` turns `profiles_per_1kwh_year.csv` × a sourced yearly kWh into that format, so our dataset drops in the same way as a teammate's.

- Columns: `building_id, scenario, timestamp_utc, demand_kwh, data_origin, energy_sharing_eligible, source_typology, hypothetical, training_eligible`. `data_origin` = `SYNTHETIC_GOIENER_BCN2025_FIT`, `hypothetical` = true, `training_eligible` = false (it must never be used to train a model, since it is already a model output).
- **Time:** the profiles are 8,760 hours of local clock time with 24 hours every day. The export moves them to UTC (`2024-12-31T23:00Z` … `2025-12-31T22:00Z`). On 30 Mar the 02:00 local hour does not exist, so its kWh is added to the 03:00 hour; on 26 Oct the 02:00 hour happens twice, so its kWh is split over both. The yearly kWh does not change.
- **ASSUMPTION:** `energy_sharing_eligible` = true for every building, because these are estimates made for planning sharing. Change it if a teammate decides otherwise.
- **The yearly kWh is not in the profile.** It comes from the cases CSV, one row per building and scenario with `source_url` and `derivation_note`; both are copied into `<out>.provenance.json`. If the cases CSV has no `scenario` column, each row becomes low / base / high = 0.75 / 1 / 1.25 × the kWh.
- Inputs used: `examples\a160_demand_cases.csv` (A160 and its three neighbours; low / base / high kWh are the sourced values from Sindhuja's `rooftops_repowered_v2` provenance, references R13–R18, not 0.75 / 1.25) and `examples\cep9_demand_cases.csv` (CEP9 members, base kWh from `cep9_size_cases_input.csv`).
- Check by hand: each building and scenario has 8,760 rows, `demand_kwh` sums to its `yearly_kwh` in the cases CSV, and the highest hour is under 5 × the average hour (A160 base: 865,279 kWh, highest hour 296 kWh = 3.0 ×).

```
python -m step05_forecast_demand.barcelona_pseudo_demand --out examples\pseudo_demand_bcn_2025 --export-contract examples\a160_demand_cases.csv examples\pseudo_demand_bcn_2025\a160_hourly_demand_scenarios.csv
python -m step05_forecast_demand.barcelona_pseudo_demand --out examples\pseudo_demand_bcn_2025 --export-contract examples\cep9_demand_cases.csv examples\pseudo_demand_bcn_2025\cep9_hourly_demand_scenarios.csv
```
