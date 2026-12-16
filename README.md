# GridFlow — Hourly Energy Consumption Forecasting

GridFlow is a notebook-based time-series learning project that compares **LSTM** and **GRU** recurrent neural networks for forecasting hourly electricity consumption from historical data.

The notebook uses the Hourly Energy Consumption dataset published on Kaggle and explores preprocessing, model training, and evaluation on unseen time-series data.

## Project contents

- **Energy consumption prediction using LSTM-GRU in PyTorch.ipynb** — main walkthrough and experiments.
- **requirements.txt** — Python dependencies.
- **data/** — location for the downloaded dataset.
- **models/** — location for model artifacts.
- **imgs/** — result visualizations.

## Dataset

Download the [Hourly Energy Consumption dataset](https://www.kaggle.com/robikscube/hourly-energy-consumption) and place the required CSV file(s) in the data/ directory as expected by the notebook.

The dataset contains hourly electricity consumption observations for multiple regions in the United States. Check the notebook's data-loading cells for the exact file name and columns expected.

## Run the notebook

### 1. Clone this repository

    git clone https://github.com/SAMEERSHARMA2804/GridFlow-Industrial-Peak-Load-Energy-Demand-Forecaster.git
    cd GridFlow-Industrial-Peak-Load-Energy-Demand-Forecaster

### 2. Create an environment and install dependencies

    python -m venv .venv

**Windows PowerShell**

    .venv\Scripts\Activate.ps1

**macOS / Linux**

    source .venv/bin/activate

Then install and launch Jupyter:

    pip install -r requirements.txt
    jupyter notebook

Open the notebook and run the cells in order. A GPU is not required for the basic experiments; Google Colab can be used if local compute is limited.

## Models and evaluation

The notebook explores LSTM and GRU models for one-step-ahead hourly consumption prediction and compares their results using the metrics and plots produced in the notebook. Review the notebook outputs for the actual run-specific results; no fixed accuracy figure is claimed here.

## Attribution

The notebook explicitly references the original project by **Amir Masoud**: [amirmasoudsfd/energy-consumption-prediction](https://github.com/amirmasoudsfd/energy-consumption-prediction). This repository should be understood as an adaptation/learning copy of that work. Please retain the upstream attribution and consult the original project for its license and full history.

## Limitations

- Dataset files are not included; download them from the source above.
- Results depend on the selected region, preprocessing, train/test split, and training configuration.
- This is an educational forecasting project, not a live grid-operations service.