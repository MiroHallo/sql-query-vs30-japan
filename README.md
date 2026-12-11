# SQL Query Tool for V<sub>S30</sub> data in Japan

SQL Query Tool for V<sub>S30</sub> for seismic hazard analysis in Japan (derived from J-SHIS).

<a href="#cite"><img src="https://img.shields.io/badge/CITE%20AS-grey?style=flat" alt="Cite As"></a>
[![DATABASE](https://img.shields.io/badge/DATABASE-10.5281%2Fzenodo.19379171-%23007EC6?style=flat)](https://doi.org/10.5281/zenodo.19379171)
[![SOFTWARE](https://img.shields.io/badge/SOFTWARE-10.5281%2Fzenodo.19386410-%23007EC6?style=flat)](https://doi.org/10.5281/zenodo.19386410)

![Python](https://img.shields.io/badge/Python-%233776AB?style=flat&logo=python&logoColor=white)
[![PEP8](https://img.shields.io/badge/code%20style-pep8-brightgreen?style=flat&labelColor=%233776AB)](https://www.python.org/dev/peps/pep-0008/)
![SQLite](https://img.shields.io/badge/SQLite-%23003B57?style=flat&logo=sqlite&logoColor=white)

---

This tool is intended for the reading and querying the SQLite 
database with a processed subset of the J-SHIS seismic hazard data (National
Research Institute for Earth Science and Disaster Resilience, NIED). It is 
specifically designed as a computational tool for high-performance spatial 
queries in seismic hazard and risk analysis and site effect modeling.
By replacing conventional coordinate transformation lookups with a fast, cached projection 
algorithm, the tool accelerates multi-site distance calculations by 11x (legacy environments) 
to 24x (modern environments), making it well-suited for extensive site-response workflows. 
To support seamless integration into diverse research and engineering pipelines, it is 
rigorously tested across various Python versions.

## 1 TARGET DATABASE

  Hallo, M. (2026). Research Dataset: Optimized Site Parameters Vs30 for Seismic Hazard Analysis in Japan (derived from J-SHIS) (v1.0) [Dataset]. Zenodo. [https://doi.org/10.5281/zenodo.19379171](https://doi.org/10.5281/zenodo.19379171)

## 2 TECHNICAL IMPLEMENTATION

Python 3, SQLite, SQL engine, Automatic database download, Coordinate-based indexing, Fast UTM projection

*   **Zero-Configuration:** The script automatically resolves the DOI, downloads the latest SQLite database from Zenodo, and stores it locally.
*   **High-Speed SQL Queries:** Uses an optimized SQLite container with spatial indexing for rapid coordinate-based lookups.
*   **Fast UTM Projection:** Replaces standard GeoPandas `estimate_utm_crs()` lookups with a direct UTM zone calculation and internal CRS caching, delivering an 11x–24x speedup for exact metric distance calculations.
*   **Batch Processing:** Supports automated processing of target locations from ASCII text files.
*   **Professional Output:** Generates clean, fixed-width formatted reports with metadata.
*   **Cross-Version Compatibility:** Fully tested across Python 3.8.20–3.14.4 and SQLAlchemy 2.0.48–2.1.10 ecosystems, ensuring reliable, warning-free execution in legacy and modern setups.

## 3 PACKAGE CONTENT

1. `jshis_sqlite_query.py` - Python script
2. `example_targets.txt` - Example of input text file with target locations
3. `requirements.txt` - pip requirements file for instalation of dependencies

## 4 REQUIREMENTS

  Python: Version 3.8 or higher (tested on 3.8.20 - 3.14.4)
  
  Libraries: pandas, geopandas, sqlalchemy, requests, shapely
  
  Install dependencies via pip:

```bash
pip install -r requirements.txt
```

## 5 USAGE

1. Prepare your `example_targets.txt` input file (longitude-latitude pairs)
2. Run the tool: `python3 jshis_sqlite_query.py`
3. Check `example_results_vs30.txt` for the output V<sub>S30</sub>

## 6 EXAMPLE OUTPUT

This tool extracts site-specific V<sub>S30</sub> for a set of target Longitude-Latitude 
pairs from a SQLite database for Japan. Results are automatically saved to a 
formatted text file.
```text
# RESULTS OF VS30 FOR TARGET LOCATIONS
# Generated on: 2026-12-11 07:42:57.783795
# Target_Lon Target_Lat Lon Lat Vs30(m/s) AF(-) Dist(km)
136.9878 36.8520 136.9867 36.8515 194.5 1.8484 0.113
136.7053 34.4871 136.7047 34.4865 392.5 1.0162 0.091
136.6515 36.5661 136.6523 36.5661 338.8 1.1520 0.072
136.2588 35.2675 136.2585 35.2682 184.1 1.9374 0.082
136.2133 36.0639 136.2148 36.0640 166.8 2.1073 0.136
```

## 7 COPYRIGHT

Copyright (C) 2026 Kyoto University

This program is published under the GNU General Public License (GNU GPL).

This program is free software: you can modify it and/or redistribute it
or any derivative version under the terms of the GNU General Public
License as published by the Free Software Foundation, either version 3
of the License, or (at your option) any later version.

This code is distributed in the hope that it will be useful, but WITHOUT
ANY WARRANTY. We would like to kindly ask you to acknowledge the authors
and don't remove their names from the code.

You should have received a copy of the GNU General Public License along
with this program. If not, see <http://www.gnu.org/licenses/>.

<a name="cite"></a>
## 8 CITE AS

If you use this tools suite, please cite both the original database and the software as follows:

### For the database:
> Hallo, M. (2026). Research Dataset: Optimized Site Parameters Vs30 for Seismic Hazard Analysis in Japan (derived from J-SHIS) (v1.0) [Dataset]. Zenodo. [https://doi.org/10.5281/zenodo.19379171](https://doi.org/10.5281/zenodo.19379171)

### For the source data:
> Wakamatsu, K., Matsuoka, M. (2013). Nationwide 7.5-arc-second Japan engineering geomorphologic classification map and Vs30 zoning. Journal of Disaster Research 8(5), 904–911. [https://doi.org/10.20965/jdr.2013.p0904](https://doi.org/10.20965/jdr.2013.p0904)

> Wakamatsu, K., Matsuoka, M. (2020). Update of the nationwide 7.5-arc-second Japan engineering geomorphologic classification map and Vs30 zoning. Bulletin of Japan Association for Earthquake Engineering 40, 24–27 (in Japanese).

> Fujimoto, K., Midorikawa, S. (2006). Relationship between average shear-wave velocity and site amplification inferred from strong motion records at nearby station pairs. Journal of Japan Association for Earthquake Engineering 6(1), 11–22 (in Japanese). [https://doi.org/10.5610/jaee.6.11](https://doi.org/10.5610/jaee.6.11)

### For the specific software version:
> Hallo, M. (2026). SQL Query Tool for Vs30 data in Japan (v1.3) [Software]. Zenodo. [https://doi.org/10.5281/zenodo.19386410](https://doi.org/10.5281/zenodo.19386410)