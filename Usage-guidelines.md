These guidelines are meant to ensure that data analysis is structured, understandable and reproducible. It concerns things like folder structure, naming conventions, paths, etc. Having worked in single cell analysis for about 3 years now, there are some issues that repeatedly come up and that really drive you crazy after a while, so it's good to prevent some of them by introducing some structure. 

**Note**: some items may seem like a total overkill. Wait until you work together on a data-analysis project and someone else tries to run your notebooks, or until you have to re-generate your results from a year ago. These usage principles will start to make sense then. 

## Folder structure
I generally recommend the following structure:
- notebooks: jupyter notebooks with the actual analysis
- figures*: figures saved within the notebooks
- resources*: extra files like important papers, slides that your collaborators have shared with you, etc. 
- data*: raw data for this analysis. 
- cache*: chached intermediate results, usually as `pickle` or `h5ad` fileas
- utils*: things like python or R scripts used in the analysis, or an exported conda environment

Items marked with a * are not uploaded to github and only exist to your local machine. 

## Naming conventions
After a while, jupyter notebooks accumulate and it get's really hard to tell what's being done in which notebook. I therefore recommend to settle for naming conventions early on, something like

`INITIALS_DATE_SHORT_TITLE`

## Package versions & conda environments
To ensure that results are reproducible, I definitely recommend to use [anaconda](https://www.anaconda.com/) or miniconda and to use one environment per data analysis project. 

## Notebooks

## Data

## Caching

## .gitignore and .gitkeep files

## Issues and pull requests

## paths




