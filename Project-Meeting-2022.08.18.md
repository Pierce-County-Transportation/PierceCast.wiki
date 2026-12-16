Date: 2022-08-18

Attendees:
`Nagendra, Joel, Jeff, Hannah, Aditya (RSG)`, 

`Aaron (DKS)`,

`Gary, Neil, Jesse, Mason (Pierce County)`

**Action Items**

> - Nagendra to setup next meeting
> - Aditya to work on integrating the traffic counts and screenline data.
> - Aditya to update the latest survey data received from PSRC
> - DKS to work on a DTA model prototype with focus on South Hill subarea
> - DKS to develop a  data collection and calibration plan
> - County to forward INRIX speed data
> - County to forward Streetlight OD data with district\zone equivalency

## PierceCast Model
- Discussed model development process:

  - Used 2018 SoundCast setup as a starting point for PierceCast Model
  - Setup the model locally and ensured replicability of the results
  - Updated the summary scripts to produce Pierce County specific results for easier calibration and validation
  - Updated Pierce County specific inputs like network, zones, and land-use data.
  - Added enhancements to the model - household level sampling, telecommute model (DaySim), PopulationSim repop (PopulationSim)
  - Next steps include Model Calibration & Validation, Sensitivity Tests, and Documentation and Training.

- Currently on Model Calibration and Validation step:

  - Pierce County working on processing hourly traffic count (**done**), transit boardings, streetlight, and Inrix speed data.
  - Aditya is working on integrating the daily traffic count and screenline data.
  - Aditya is processing the new survey data reweighted to address biases and obtained from PSRC with weights specific to Pierce County
  - Pierce County working on processing land-use data

- The model, scenario related inputs, PopulationSim setup, and model documentation are versioned privately on GitHub repository.

  - Model - https://github.com/Pierce-County-Transportation/PierceCast/
  - Scenario Inputs - https://github.com/Pierce-County-Transportation/PierceCastScenarioInputs/
  - PopulationSim Setup - https://github.com/Pierce-County-Transportation/PierceCastPopulationSim
  - Documentation - https://github.com/Pierce-County-Transportation/PierceCast/wiki

  Request to access these repositories by specific individuals should be directed to Nagendra Dhakar [RSG].

## DTA Model

- DTA model is in the early stages of development as it follows PierceCast model.
- The initial stage of development is focused on South Hill subarea which will include full network detail like signalized intersections on corridor and key access points.
- The current goal is to define and refine a process that can automate the development of inputs using the PierceCast model inputs and outputs, and application of the model with minimal manual intervention.
- The automation step will ensure consistency between the PierceCast and DTA model networks.
- The final version of the model will include the larger subarea including the South Hill.
- The model will calibrated to link and specific intersection volumes.
- DKS will start working on the final version of the DTA model after the completion of PierceCast model
- DKS received network inputs (shapefiles), PierceCast model, and Emme databank (outputs). from RSG.
- Pierce County provided a good number of link counts for calibration.
- The smaller model (focused on South Hill subarea) is expected to be completed in two weeks. DKS to provide an idea on the timeline for final version of the model once the level of effort is determined on the smaller model.
- DKS is working on calibration plan where they will also work on data collection plan. The plans will be documented and shared with Pierce County for any additional data requests.

## Data
- **Land use data**
  - County is working with PSRC in updating the land use data.
  - Stefan (PSRC) pointed to their land use allocator tool (https://github.com/psrc/soundcast_landuse_scenario_builder). Nagendra to take a look. 
- **INRIX speed data** 
  - County have the data processed. Will forward in the existing format for RSG\DKS to review. 
  - In addition to DTA corridor speed validations, the data could be useful for volume delay function adjustments in the PierceCast model.
- **Streetlight OD data** 
  - The data is in 22 districts. 12 districts in pierce county. 
  - Gary to forward zone equivalency and data. 
  - The data would be useful in comparing model OD flows. 
- **Traffic counts**
  - County is working on hourly traffic count data (**done**).
- **Transit boardings** 
  - County is reviewing the transit boarding data Aditya shared.

## Other (Model Application Support)
- RSG is currently contracted to work on developing 2050 scenario.
- County needs more guidance on when and how to use different features like policy levers, tolling, mileage based fees, etc. offered by the PierceCast model when building scenarios.
- The assistance may include development of land-use scenarios and transportation scenarios.
- County has an upcoming plan update in Dec 2024 for which the work on testing alternatives will start in early 2023.
- Jeff to follow up with Gary with additional questions.
- RSG to provide the model application support estimated in 2-3 weeks.

## Project Management
- Nagendra has relocated to India and will continue managing the project from there. The project team to always include Aditya in email communications. 
