# SCP Group data management wiki

The SCP filestore can be found under SEI-Y RESEARCH GROUPS > SCP Group.

## Folder structure
We suggest a folder structure of:

* PROJECTS
  * Archive
    * 2014-2015_Project_A
    * 2016_Project_B
  * 2016_Project_C
  * 2019_Project_D
  * 2019_Project_E
* DATASTORE
  * GIS
  * FAOSTAT
    * Agriculture
* DATABASES


## Metadata
The above is just an example but illustrates some of the conventions we should implement. Each folder containing data should also contain three accompanying files:


    * a **readme.md** file containing: title, description, uses, users, useful scripts, url, how to install (if relevant), dependencies (if relevant).
    * a **metadata** file containing: the date of last update, url to download data (if available).
    * a **units **file containing a table with columns: variable, unit name, conversion to SI unit value, SI unit.

## Folder name conventions
- There should be no spaces.

- Dashes signify a relationship (belongs to) e.g. `trase-storage`

### Folder structure
 - Top-level folder names are in capitals `PROJECT_NAME`
 - Second level directories are Have the initial word capilaised `Source_data`
 - Further nested tiers will all be in lower case `extra_files`

### Project folder reference
  Project folders should be titled with the year of the project, followed by an underscore and then the name of the project. 

If the project spans across several years, when it is finished the project folder should include the start and end year, e.g. `2016-2018_ABC_carbon_footprint`. 

If it is an active project, only include the start year. Underscores represent spaces, dashes represent a subset. Make sure years are zero padded where necessary (e.g. April 2018 should be 2018-04, not 2018-4).

## File name conventions
File names should start with the year-month-date, or appropriate timeframe, followed by file name.

## Archives
Archive folders will be used to store old projects/versions of files that we want to keep for any reason. They can be used within project or dataset folders too.

## Text file format
All README and documentation files should be Markdown files with the `.md` suffix. See: https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet#lists.

## Units
If possible units must either be Système international (SI) or discipline specific units  E.g. production should be in tonnes, area in Ha and yield in tonnes per Ha. 

All units within a project shall be consistent within a project, and if not explicitly specified with each document, a conversion table between units, including that to SI shall be supplied. See [Units Page](https://github.com/scpyork/data_management/wiki/Units)

