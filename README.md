# Sepsis Reasoning Cues - Model Development and Interface Design

This repository demonstrates the model training, patient selection, and dashboard design for the CHI'26 paper "Intelligent Reasoning Cues: A Framework and Case Study of the Roles of AI Information in Complex Decisions", and the subsequent survey study of clinical decision-making using different types of AI advice.

![Screenshot of the reasoning cue dashboard, with a callout for the patient vignettes.](/assets/study-interface.png)

The local demo includes patient data from MIMIC-IV for only the six patients used in the study (in `/data`). For the complete preprocessed dataset, please contact the authors. 

## System Requirements

Tested with Python 3.11 (installed using conda) and NodeJS v24 (installed using nvm), on a 2023 MacBook Pro with 32 GB RAM. Required packages are listed in `requirements.txt`.

Installing and setting up should take no more than a few minutes.

## Setup Instructions

To set up, `cd` into the main repository directory, and run
`pip install -r requirements.txt`. Then `cd` into the `client` directory and run
`npm install && npm run build`.

**For production mode:** make sure you have a service account key JSON file that can access the GCS bucket,
and set the environment variable like so: 

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/your/service-account-key.json"
```

**Viewing reasoning cues:** Run `python -m server` to start the Flask server. Then visit [http://localhost:4999](http://localhost:4999). You can view an example reasoning cue as it would have been shown to survey participants by visiting the [/embeddable](http://localhost:4999/embeddable?dataset=weighted&id=33742242&ts=12&interface=treatment_recommendation) endpoint (edit the URL parameters to show the `treatment_recommendation`, `best_options`, or `worst_options` interfaces).

## Model Training and Upload

The `sepsis_models` directory shows how the autoencoder was trained to produce the reasoning cues in our study. See the `load_reasoning_cues.ipynb` notebook for the full source code. (Please note that this script requires a custom preprocessed version of MIMIC-IV to work; please contact [the authors](mailto:venkatesh.sivaraman.98@gmail.com) if you would like to run this code as-is.)

## Setting Up Qualitative Study Protocol

The study protocol is located in `study_protocol.json`. It can be uploaded to GCS to use in a deployed version of the site.

Participant accounts can be set up locally by running `python blueprints/users.py`.

## Retrospective Evaluation

A retrospective evaluation of the model's recommendation quality using weighted importance sampling (WIS) is provided in `sepsis_models/evaluate_recommendations.ipynb`. The full dataset is required to reproduce the results in the paper (and will take approximately 15 minutes to run). A small demo dataset is provided to run the code (should take < 1 minute to run), but the results are **not** guaranteed to be similar at all to the reported results because of the small sample size.