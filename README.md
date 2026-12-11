# Utility-Level Optimal Dispatch with Carbon Compliance Costs

This repository contains data and code to model the optimal dispatch of Seattle City Light, taking carbon compliance regulations into consideration.

The `data` folder contains the raw and cleaned input data used in our model.

The `graphs` folder contains visualizations of the input data. It also contains two notebooks (`01_eia930_figures.ipynb` and `02_caiso_price_and_figures.ipynb`) used for data pre-processing and generating these visualizations; details about the pre-processing steps are documented in the notebooks.

The notebook `model.ipynb` implements the models and experiments. It contains a function to read in all necessary data from `data`, so after cloning this repository, the notebook can be run on its own to replicate the results of our work. The notebook logs results data in its output, and contains a section at the end to analyze and visualize the results. These visualizations can also be viewed in the `results` folder.
