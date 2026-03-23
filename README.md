# CM3070: Weather Prediction with Deep Learning

This is my research project for my CM3070 Final Project for UoL. It's a study of the application of deep learning techniques to make weather predictions.

The project utilises the [Historical Hourly Weather Data 2012-2017](https://www.kaggle.com/selfishgene/historical-hourly-weather-data) dataset from David Beniaguev on Kaggle, and utilises LSTM nodes for RNN modelling.

## Installation & Execution

To run this notebook, please ensure that Conda is installed.

1. Extract the project files to a local folder.
2. Open a terminal in the root project folder (the folder containing `environment.yml`).
3. Create the Conda environment by running:

   `conda env create -f environment.yml`

4. Activate the environment:

   `conda activate cm3070`

5. Launch Jupyter Notebook or JupyterLab from the same folder, for example:

   jupyter notebook

   or

   jupyter lab

6. Open the notebook file and run the cells in order.

If the environment already exists, steps 3 and 4 may be replaced with simply activating the existing environment.

All data is included in the `data/` folder where it is addressed by the notebook.

The pinned release includes the model artifacts so that executions will not require compiling the models from scratch.
