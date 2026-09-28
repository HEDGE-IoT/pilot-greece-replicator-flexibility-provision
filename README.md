# QUE Flexibility Workflow

## Overview

QUE's flexibility workflow supports local flexibility provision in the Northern Greece replicator of the HEDGE-IoT project. The solution builds on QUE's flexibility-analysis approach and applies it to pseudonymised household energy data to identify load-shifting opportunities.

The workflow consumes time-aligned household consumption profiles and appliance-level estimates, builds baseline and optimized day-ahead profiles, and evaluates how flexible loads can contribute to predefined energy-flexibility objectives.

## Core Capabilities

- **Data ingestion**: Consumes 15-minute pseudonymised household total-consumption profiles through the ICCS REST API. Appliance-level series can be processed from physical submeters or NILM-based estimates; in the Northern Greece replicator, appliance-level inputs are provided through ICCS NILM-based disaggregation.
- **Baseline forecasting**: Generates household baseline forecasts on demand through a self-contained model-preparation and inference process. Historical consumption, temporal features and, where available, weather, PV and other contextual data are used to characterise recurring consumption and appliance-use patterns.
- **Flexibility extraction**: Identifies temporally deferrable household loads and constructs feasible shifting windows while preserving daily energy balance and accounting for operational, behavioural and comfort constraints.
- **Counterfactual analysis**: Compares generated baselines with optimized day-ahead profiles for flexible assets to estimate each asset's contribution to selected flexibility objectives.

## Supported Flexibility Objectives

The workflow can assess several flexibility scenarios:

- Tariff-based cost minimisation.
- PV self-consumption maximisation, where PV information is available.
- Avoidance of peak demand or congestion periods.
- Demand-response-oriented load shifting.

## Outputs

Depending on the available data and selected scenario, the workflow can produce:

- Estimated shiftable energy.
- Timing of flexibility opportunities.
- Changes in peak demand.
- Estimated tariff-related cost savings.
- Estimated PV self-consumption impacts, where PV data are available.
- Day-ahead optimized profiles for flexible assets.


## Data Scope

### Data used in the current Northern Greece replicator

- Pseudonymised household total-consumption profiles.
- NILM-derived appliance-level estimates.
- Historical consumption and temporal features for baseline forecasting.
- Weather, PV and other contextual variables only where available and relevant to the assessment scenario.


## Privacy and Governance

The workflow operates on pseudonymised household data. Customer-level load profiles and appliance-level consumption patterns are privacy-sensitive and should be handled under the project's security, access-control and GDPR-aligned data-governance requirements. Only the data needed for the selected replicator assessment scenario should be processed.

## Current Status

The planned assessment for the replicator covers:

- Data completeness.
- Baseline-forecast accuracy.
- Estimated shiftable energy.
- Potential peak reduction.
- Tariff-related savings.
- Potential PV self-consumption improvement where the necessary PV data exist.

