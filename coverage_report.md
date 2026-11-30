# Census scraper coverage assessment

Review date: November 8, 2026. Saved download artifacts are dated November 4, 2026.

## Assessment

The scraper discovered all 89 datasets officially designated as time series in the Census Data API catalog. However, only 56 datasets have successful completion manifests. There are also confirmed geographic omissions and measurement/series classification problems within outputs marked successful.

The collection should not be described as a complete download of all Census time series. The 62.9% completion rate below measures dataset endpoints with successful manifests, not the proportion of available series or observations captured.

## Scope and method

This was a read-only review of the scraper implementation, README, saved catalog, run log, all 56 completion manifests, saved dataset metadata, and selected series files. The live Census API catalog and selected official variable and geography documentation were compared with local artifacts. The scraper was not changed and no dataset downloads were rerun.

The live full API catalog contained 1,817 datasets, of which 89 were flagged as time series. All 89 were under `/timeseries`, and their endpoint IDs exactly matched the saved `data/Census/catalog.json`: no missing or extra IDs.

This definition excludes separate annual or other releases outside the API's official time-series designation. Such releases may support longitudinal analysis but are outside this scraper's default scope.

## Dataset completion

| Local result | Datasets | Share of 89 selected datasets |
| --- | ---: | ---: |
| Successful completion manifest (`ok`) | 56 | 62.9% |
| Logged error | 28 | 31.5% |
| No logged result or completion manifest | 5 | 5.6% |

The 56 completed manifests report 1,469,929 series and 111,305,915 observations. These are scraper-reported counts, not independently verified counts of correct, distinct source series. They exclude unfinished outputs.

There is no saved `data/Census/run_summary.json`. Together with the five missing completion records, this means the saved artifacts do not establish that the overall run finished.

### Completion by family

“Marked complete” means an `ok` manifest exists; it does not establish completeness or correctness within the dataset.

| Dataset family | Available | Marked complete | Logged errors | No completion record |
| --- | ---: | ---: | ---: | ---: |
| Annual Integrated Economic Survey | 1 | 1 | 0 | 0 |
| Annual Survey of Manufactures | 9 | 9 | 0 | 0 |
| Business Dynamics Statistics | 1 | 0 | 0 | 1 |
| Economic indicators | 21 | 21 | 0 | 0 |
| Government employment, finances, pensions, and organization | 7 | 7 | 0 | 0 |
| Health insurance estimates | 1 | 1 | 0 | 0 |
| Household Pulse surveys | 2 | 2 | 0 | 0 |
| International Database | 2 | 2 | 0 | 0 |
| International trade | 36 | 9 | 23 | 4 |
| Poverty estimates | 3 | 3 | 0 | 0 |
| Postsecondary Employment Outcomes | 2 | 0 | 2 | 0 |
| Quarterly Workforce Indicators | 3 | 0 | 3 | 0 |
| Survey of Market Absorption | 1 | 1 | 0 | 0 |
| **Total** | **89** | **56** | **28** | **5** |

### Datasets without completion records

| Dataset ID | Observed local state |
| --- | --- |
| `timeseries/bds` | Series directory contains 219,521 files; no completion manifest or logged result |
| `timeseries/intltrade/exports/enduseexport` | Series directory contains 210,117 files; no completion manifest or logged result |
| `timeseries/intltrade/exports/usda` | No series directory, completion manifest, or logged result |
| `timeseries/intltrade/imports/naicsimport` | No series directory, completion manifest, or logged result |
| `timeseries/intltrade/imports/usda` | No series directory, completion manifest, or logged result |

The two populated directories are unfinished or unverified outputs. File counts do not prove their validity or completeness. Missing log records do not establish whether a worker started processing a dataset.

## Gaps and classification problems in successful outputs

### Geographic coverage

The scraper selects the first geography query that returns data rather than enumerating all available geography levels. Of the 56 completed datasets:

| Selected geography query | Datasets |
| --- | ---: |
| National (`us:*`) | 44 |
| World (`world:*`) | 7 |
| Historical countries and areas | 2 |
| GENC countries and areas | 2 |
| Wyoming elementary school districts | 1 |

National-only coverage is appropriate for some endpoints, but it omits available subnational data in multiple manufacturing, government, health-insurance, and survey endpoints. A wildcard covers the selected geography level; it does not imply all levels were downloaded.

Confirmed examples:

- `timeseries/poverty/saipe` saved 40 national series. Census also exposes state and county geographies, which were not selected.
- `timeseries/poverty/saipe/schdist` saved four series using `school district (elementary):*` within `state:56` (Wyoming). Other states and the secondary, unified, and administrative-area district types were not selected.
- The two completed state-HS trade endpoints selected historical-country geography. Other available geography categories were not downloaded by those queries.

### International Database, single-year age and sex

`timeseries/idb/1year` is marked successful with 908 series and 104,604 observations, but reports **7,897,602 duplicate rows dropped**.

Its series keys contain geography and `GEOCOMP`, while `AGE`, `SEX`, `YR`, and `POP` are treated as measurement variables. Age and sex should distinguish population series. The implementation keeps the first observation for each inferred series/time pair, so distinct age/sex records are collapsed. This is a confirmed grouping problem, not simply an endpoint download failure.

### Annual Survey of Manufactures, value2017

`timeseries/asm/value2017` is marked successful with 48,135 series, all using `INDLEVEL` (industry level) as the measurement.

Official metadata identifies `NAPCSDOL` as sales, shipments, or revenue, with related imputation and relative standard-error variables. These were not emitted as measurement series. The scraper's code-detection rule rejects numeric variables whose labels contain the word “code,” which also appears in these measurement labels.

A checked output retains `NAPCSDOL`, `NAPCSDOL_IMP`, and `NAPCSDOL_S` under observation `attributes`. Therefore, the finding is misclassification and failure to produce the intended measurement series; it is not evidence that every underlying revenue value is absent from the files.

### Time-series fragmentation

The following successful outputs consist entirely of one-observation series:

| Dataset | Series | Observed series-key issue |
| --- | ---: | --- |
| `timeseries/eits/mhs` | 5,500 | `time_slot_id` is part of series identity |
| `timeseries/hps` | 6,111 | Survey year and week are part of series identity |
| `timeseries/hhpulse` | 468 | Cycle is part of series identity |

These outputs fragment history rather than assembling observations over time into the intended series. One-observation series are not inherently invalid, but the combination of temporal dimensions in the key and every series having one observation identifies a structural concern here. This does not by itself prove those source observations were never fetched.

### Survey of Market Absorption

`timeseries/soma` is marked successful with 105,189 series and 803,971 observations, but reports **564,153 duplicate rows dropped**. The scraper kept the first inferred series/time observation. The dropped records need source-level investigation to determine which additional dimensions or duplicate-handling rules are necessary.

## Logged execution failures

The 28 error results comprise:

- **23 international-trade endpoints:** primarily HTTP 524 timeouts and HTTP 400 geography-query errors. Some failed during geography probing; others reached data fetching and decade fallback.
- **Three QWI endpoints:** `timeseries/qwi/rh`, `timeseries/qwi/sa`, and `timeseries/qwi/se`, all with geography-related query errors.
- **Two PSEO endpoints:** `timeseries/pseo/earnings` failed because rows had no recognized time column; `timeseries/pseo/flows` failed on geography queries.

The complete per-endpoint errors are preserved in `data/Census/run_log.csv`. An error in the log identifies a failed attempt; it does not establish that Census lacks the dataset or that retrying the same request will resolve it.

## Date coverage and implementation risks

The completed state-HS export and import outputs end at December 2020 and use historical-country geography. Related state-NAICS outputs extend through September 2026. This is a date/geography coverage concern requiring targeted source comparison; the differing end dates alone do not prove a failed request.

Additional risks identified in the implementation:

- Decade fallback can return partial results as successful when some decade requests fail. This is an implementation risk; the review did not establish a specific affected completed dataset.
- Without `--since`, decade fallback begins at 1940, whereas the initial request begins at 1900.
- Resume uses manifest status, without checking whether the requested date range or other selection settings changed. A rerun can skip an output generated under different settings.
- Variable selection and series-key inference are heuristic, so successful execution does not establish that all measurements and dimensions were represented correctly.

## Interpretation and recommended follow-up

There are two separate problems: incomplete execution across selected datasets, and incomplete or incorrectly structured coverage within completed datasets. Retrying only the 28 logged errors would not resolve all findings.

Recommended priorities:

1. Investigate the five missing completion records and preserve the unfinished outputs for comparison.
2. Correct IDB age/sex grouping, ASM measurement classification, and temporal dimensions used as series keys.
3. Agree on required geographic coverage, then enumerate the corresponding geography levels and entities.
4. Diagnose trade, QWI, and PSEO request requirements using small source queries before another full download.
5. Validate representative observations and date ranges against the API, then retry affected datasets into a separate output location.

## Limits of this review

This was a catalog, metadata, manifest, log, and selected-output comparison. It was not an exhaustive integrity scan of every series file or an observation-by-observation reconciliation against Census. Manifest totals were not independently verified against all physical output files. The review does not establish an exact percentage of missing source observations, full current-date coverage, or correctness of every successful dataset.

## Evidence and references

Local evidence:

- `census_scraper.py`: request planning, geography selection, key inference, duplicate handling, resume, and write behavior.
- `data/Census/catalog.json`: the 89 selected dataset IDs.
- `data/Census/run_log.csv`: 84 results, including 28 errors and duplicate-drop warnings.
- `data/Census/metadata/`: saved variable and geography definitions.
- `data/Census/series/*/_manifest.json`: the 56 completed dataset manifests and their series entries.
- Selected series JSON files, including ASM value2017 and IDB single-year outputs.

Official Census references consulted:

- [Full API catalog](https://api.census.gov/data.json)
- [Time-series catalog](https://api.census.gov/data/timeseries.html)
- [Time-series machine-readable catalog](https://api.census.gov/data/timeseries.json)
- [SAIPE geography list](https://api.census.gov/data/timeseries/poverty/saipe/geography.html)
- [SAIPE school-district geography list](https://api.census.gov/data/timeseries/poverty/saipe/schdist/geography.html)
- [IDB single-year variable definitions](https://api.census.gov/data/timeseries/idb/1year/variables.html)
- [ASM value2017 variable definitions](https://api.census.gov/data/timeseries/asm/value2017/variables.html)
- [Household Pulse variable definitions](https://api.census.gov/data/timeseries/hps/variables.html)
- [Manufactured Homes Survey variable definitions](https://api.census.gov/data/timeseries/eits/mhs/variables.html)
- [State-HS import geography list](https://api.census.gov/data/timeseries/intltrade/imports/statehsimport/geography.html)
- [State-HS export geography list](https://api.census.gov/data/timeseries/intltrade/exports/statehsexport/geography.html)
