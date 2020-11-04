These guidelines are meant to ensure that our notebooks are runnable by as many people as possible and can be used to easily reproduce the analysis we did in the CellRank paper. There is a top level split of the repository into `notebooks`, `figures`, `data` and `cache`. In the following, we will go through these and through a couple of general usage principles. 

## Notebooks and figures
The notebooks and figures folders have sub-folders that relate to specific figures/datasets. The general idea is that `notebooks` and `figures` should have the same folder structure. 

### Notebooks
- save under `~/notebooks/fig_X_title/` or  `~/notebooks/suppl_fig_title/`
- **Note**: there are too many supplemental figures to currently give each a number because it's quite likely these will still change. That's why for main figures, we include the number in the folder name while for supplemental figures, we do not. 
- naming conventions: call the notebook `INITIALS_DATE_fig_X_title` or`INITIALS_DATE_suppl_fig_title`
- put the date in the format YYYY-MM-DD
- structure notebooks by sections, give each section an imperative title (e.g. "Identify initial states", "Import data"), capitalize titles. 
- import data, figure and caching paths at the beginning of each notebook
- print **all relevant** package versions towards the beginning of each notebook. You can do this for most packages by calling `cr.logging.print_versions()`, however, for packages like Palantir, which aren't actual cellrank dependencies, you have to do it manually. 
- make sure your notebok is runnable, **from top to bottom**, by someone who only has the information and **the explanations** given in the notebook. If external data is needed **than comment on this** and say where it is. 

### Figures
Figures are, as the name conveys, figure specific, so we save them in folders separated by the figure name
- Write figures to `~figures/fig_X_title/` or `~figures/suppl_fig_title/`
- If you are not sure about the **number of the figure you're producing** then check in the manuscript!
- Have a `save_figure` global variable. It's really inconvenient if figures are always being written, even if one just wants to inspect the notebook

## Data and Cache
Many notebooks will use the same data, so we **do not** spit up the data folder by figures. Also, many notebooks will need the same cached results, so we won't split the cache by figures either. Instead, `data` and `cache` should have basically the same folder structure. 

### Data
- Save data under `~/data/pancreas/`, `~/data/lung`, `~/data/benchmarking` etc. 
- if possible, import data using `cr.datasets`

### Cache
- set up caching at the beginning of each notebook
- make sure the notebook is runnable without scachepy
- include the date in the cache file when you create it. Important for reproducibility. 

## Gitignore
We don't actually commit figures or data to github, so we exlucde these via their file extensions in the gitignore. We do however commit the empty folder structure to make sure this is consistent across both of us. For this, we use `.gitkeep` files. 

## Issues and PRs
Write issues and close them with PRs so that we have a history and we can go back in case we make mistakes. 



