# Comparative Analysis of ML and DL Approaches for Disease Classification from Gene Expression Profiles

Overview
--------

This repository contains a geospatial analysis notebook and supporting data used for generating figures and outputs for a paper or report.

Contents
--------

- project.ipynb — main Jupyter notebook with analyses and visualizations.
- geo_data/ — input geospatial datasets and auxiliary files.
- paper_outputs/ — figures, tables, and exported artifacts produced by the notebook.

Quick start
-----------

1. Create and activate a virtual environment:

   python3 -m venv venv
   source venv/bin/activate

2. Install dependencies (if you have a `requirements.txt`):

   pip install -r requirements.txt

3. Open the notebook:

   jupyter lab
   # then open [project.ipynb](project.ipynb)

Notes
-----

- If `requirements.txt` is missing, generate one from your environment with `pip freeze > requirements.txt`.
- Keep large raw data files in `geo_data/` and add processed subsets to `.gitignore` if needed.

License & contact
-----------------

This project does not include a license by default. Add a `LICENSE` file if you wish to specify reuse terms.

Questions or contributions: open an issue or contact the repository owner.
