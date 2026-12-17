# Example using essence_times.py to compare kissat and minisat

Requirements
- https://github.com/conjure-cp/benchmarking/blob/main/catalog_plog/conjure_kissat_minisat_config.json
- https://github.com/conjure-cp/benchmarking/blob/main/catalog_plog/essence_times.py
- https://github.com/conjure-cp/benchmarking/blob/main/catalog_plog/essence_collector.py
- https://github.com/conjure-cp/EssenceCatalog/tree/master
- Gnu Parallel
- runsolver
- conjure

```bash
python essence_times.py collect <path to EssenceCatalog> kissat_minisat_collect_essence/ conjure_kissat_minisat_config.json
time python essence_times.py solve kissat_minisat_collect_essence/ kissat_minisat_output/ limits.json
python essence_times.py process kissat_minisat_output/ kissat_minisat_conjure.csv
```
