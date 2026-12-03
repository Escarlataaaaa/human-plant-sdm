# Data sources

## GeoPlant / GeoLifeCLEF 2024

Download the CSVs from the [official GeoLifeCLEF 2024 data release](https://www.imageclef.org/node/317). Store them in `data/raw/geoplant/` with the downloaded filenames. The three CSVs listed below use Git LFS. Run `git lfs pull` after cloning to download them.

| Downloaded filename | Size (bytes) | Contents |
| --- | ---: | --- |
| `GLC24-PO-metadata-train.csv` | 502,022,409 | Labeled presence-only observations |
| `GLC24-PA-metadata-train.csv` | 97,677,806 | Labeled presence-absence survey records |
| `GLC24-PA-metadata-test.csv` | 275,277 | Test survey metadata without species labels |

### CSV headers

- PO train: `publisher,year,month,day,lat,lon,geoUncertaintyInM,taxonRank,date,dayOfYear,speciesId,surveyId`
- PA train: `lon,lat,year,geoUncertaintyInM,areaInM2,region,country,speciesId,surveyId`
- PA test: `lon,lat,year,geoUncertaintyInM,areaInM2,region,country,surveyId`

### Species labels

Use `speciesId` as the training class label. The release readmes describe it as an anonymized integer. The [GeoPlant paper's dataset documentation](https://arxiv.org/html/2408.13928) explains that the authors anonymized species names to protect sensitive occurrence locations. No official public lookup from the 2024 IDs to scientific names or families was verified. These IDs cannot be used as GBIF taxon keys. If taxonomic names are required, ask the [GeoPlant maintainers](https://github.com/plantnet/GeoPlant) about authorized access to a lookup for this release.
