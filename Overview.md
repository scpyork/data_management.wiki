# SCP Group data management wiki

## Filestore
The SCP filestore can be found under `SEI-Y\ RESEARCH\ GROUPS\ >\ SCP\ Group`. 
\*note this voids the no space idea*

## General structure

* PROJECTS (SHARED FILES)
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
The above is just an example but illustrates some of the conventions we should implement. Each project/data folder should also contain three accompanying files:

- a `readme.md` file containing: title, description, uses, users, useful scripts, url, how to install (if relevant), dependencies (if relevant).
- a `metadata.csv` file containing: the date of last update, url to download data (if available).
- a `units.csv` **file containing a table with columns: variable, unit name, conversion to SI unit value, SI unit.

## Naming Convention
- There should be no spaces.

- Dashes signify a relationship (belongs to) e.g. `trase-storage`

### Folder structure
 - Top-level folder names are in capitals `PROJECT_NAME`
 - Second level directories are Have the initial word capilaised `Source_data`
 - Further nested tiers will all be in lower case `extra_files`


## Useful scripts
If there are any script extracts not used by a project, but which may aid future users, these may be included in a useful_scripts folder. 

## Archives
Archive folders will be used to store old projects/versions of files that we want to keep for any reason. 
They can be used within project or dataset folders too.

## Text file format
All README and documentation files should be Markdown files with the `.md` suffix. See: [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet#lists).

## Units
If possible units must either be Système international (SI) or discipline specific units  E.g. production should be in tonnes, area in Ha and yield in tonnes per Ha. 

All units within a project shall be consistent within a project, and if not explicitly specified with each document, a conversion table between units, including that to SI shall be supplied. See [Units Page](https://github.com/scpyork/data_management/wiki/Units)

