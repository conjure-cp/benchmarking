python essence_times.py collect <path to EssenceCatalog> kissat_minisat_collect_essence/ conjure_kissat_minisat_config.json
time python essence_times.py solve kissat_minisat_collect_essence/ kissat_minisat_output/ limits.json
python essence_times.py process kissat_minisat_output/ kissat_minisat_conjure.csv
