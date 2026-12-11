# Checklist of alien plants in mainland Portugal

## Rationale
This repository contains the functionality to standardize the data of the Checklist of Alien Plant Species in mainland Portugal to a [Darwin Core Archive](https://www.gbif.org/darwin-core) that can be harvested by [GBIF](https://www.gbif.org/).

## Workflow

[source data](data/raw/alien_plants_portugal_copy.csv) -> Darwin Core [mapping script](src/dwc_mapping.Rmd) -> generated [Darwin Core files](data/processed/)

## Published datase

Dataset on the IPT
Dataset on GBIF

## Repository structure

The repository structure is based on [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/) and the [Checklist recipe](https://github.com/trias-project/checklist-recipe). Files and directories indicated with GENERATED should not be edited manually.

```text
├── README.md              : Description of this repository
├── LICENSE                : Repository license
├── .gitignore             : Files and directories to be ignored by git
├── alien-plant-species-portugal.Rproj : RStudio project file
│
├── src
│   ├── dwc_mapping.Rmd    : Darwin Core mapping script
│
└── data
    ├── raw                : Source data, input for mapping script
    └── processed          : Darwin Core output of mapping script GENERATED
```
## Installation

1. Click on `Use this template` to create a new repository on your account
2. Open the RStudio project file
3. Open the [dwc_mapping.Rmd](src/dwc_mapping.Rmd) R Markdown file in RStudio
4. Install any required packages
5. Click `Run > Run All` to generate the processed data
6. Alternatively, click `Build > Build website` to generate the processed data and build the website in `docs/` (advanced)

## Contributors

- Cândida Vale

## License 

[MIT License](LICENSE) for the code and documentation in this repository. The included data is released under another license.