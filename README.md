# workshop1_geopython_2025

In the repository we will upload the jupyter notebooks we will use during the introdution to python course of the [Geographic Information Sciences master program of the Vrije Universiteit Amsterdam](https://vu.nl/en/education/master/geographical-information-sciences). 

When starting, make sure to create a folder */data/input_data* where you unzip [this data](https://figshare.com/ndownloader/articles/25721754/versions/3).

The notebooks are based on [this course](https://esciencecenter-digital-skills.github.io/geospatial-python/index.html) . Below you find an overview of which workshop UNIGIS lessons are related to which episode.

| lesson workshop | teaching material it is based on |
|-------|-------|
|[01_01-raster-intro](01_day_1/01_01-raster-intro.ipynb)| [06-raster-intro](https://esciencecenter-digital-skills.github.io/geospatial-python/06-raster-intro.html)|
|[01_02-vector_data_python](01_day_1/01_02-vector_data_python.ipynb) | [07-vector-data-in-python](https://esciencecenter-digital-skills.github.io/geospatial-python/07-vector-data-in-python.html)|
|[02_01-crop-raster-data](02_day_2/02_01-crop-raster-data.ipynb) | [08-crop-raster-data](https://esciencecenter-digital-skills.github.io/geospatial-python/08-crop-raster-data.html)|
|[02_02-raster-calculations](02_day_2/02_02-raster-calculations.ipynb) | [09-raster-calculations](https://esciencecenter-digital-skills.github.io/geospatial-python/09-raster-calculations.html)|
|[02_03-zonal_statistics](02_day_2/02_03-zonal_statistics.ipynb) | [10-zonal-statistics](https://esciencecenter-digital-skills.github.io/geospatial-python/10-zonal-statistics.html)|
|[03_01-1-access-data](03_day_3/03_01-1-access-data.ipynb) | [05-access-data](https://esciencecenter-digital-skills.github.io/geospatial-python/05-access-data.html)|
|[03_02-1-access-data_chios](03_day_3/03_02-1-access-data_chios.ipynb) | [05-access-data](https://esciencecenter-digital-skills.github.io/geospatial-python/05-access-data.html)|



27072026
In the assigment data the Visual.tif were not stored as COG. To convert them to COG the following was done;

!pip install rio-cogeo

!rio cogeo create visual.tif visual_cog.tif


