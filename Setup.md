## Scenario Input Files
The [PierceCast Scenario Inputs](https://github.com/RSGInc/PierceCastScenarioInputs) contains scenario inputs to the PierceCast model. For the setup purposes we will assume that the respository is downloaded to  `C:\users\jane\piercecast_test\piercecastscenarioinputs-master` folder.

## Input Configuration
The primary control configuration for typical runs is the [input_configuration.py](https://github.com/RSGInc/PierceCast/blob/dev/input_configuration.py) file in the root directory of the Soundcast repository. This file should be updated to identify the location of model inputs prior to running. 

### Input Paths
Near the top of input_configuration.py, ensure that following parameters are accurate and point to the proper input set. 
Update the `soundcast_inputs_dir` with the path where the PierceCast scenario inputs were downloaded.

    model_year = '2018'
    base_year = '2018'
    landuse_inputs = 'land_use_2018'
    network_inputs = 'networks_2018'
    soundcast_inputs_dir = 'C:/users/jane/piercecast_test/piercecastscenarioinputs-master/inputs'

### Model Component Control
The default setting for Soundcast is to run all model components, including 
- freeflow assignment and skimming
- Daysim choice models for all simulated person-days
- global iterations between assignment and choice modeling until convergence
- truck, bike, and external trip assignment
- summaries

These components may be run or skipped individually, as defined by parameters in input_configuration.py. The default settings should not be changed to run a standard full model run. If a run is interrupted or only assignment or summary scripts need to be run, True/False statements can be used to control whether model components are executed. The following table describes the configurable parameters in input_configuration.py.

|Variable|Default Setting|Description|
|----|----|----|
|base_year|'2018'|Should be always be 2018 regardless of scenario, unless using another base year|
|model_year|'2018'| Model year used to look up year-specific inputs              |
|soundcast_inputs_dir|'C:/users/jane/piercecast_test/piercecastscenarioinputs-master/inputs'| Path to scenario inputs                                      |
|landuse_inputs|'land_use_2018'| folder name for land use inputs within scenario inputs directory |
|network_inputs|'networks_2018'| folder name for network inputs within scenario inputs directory |
|run_accessibility_calcs|True|Calculate land-use and network accessibility measures from all-streets network; only needs to be performed once during model run|
|run_setup_emme_project_folders|True|Create empty (or overwrite existing) Emme projects at initial run setup|
|run_setup_emme_bank_folders|True|Create empty emmebanks at initial setup|
|run_copy_scenario_inputs|True|Move scenario input files to model directory for more efficient data transfer|
|run_import_networks|True|Load networks to each time-of-day Emme project|
|run_skims_and_paths_free_flow|True|Default for Soundcast is free-flow assignment|
|run_skims_and_paths|True|Majority of trip assignment and skim building occurs when True|
|run_truck_model|True|Separately generate trucks and add to network|
|run_supplemental_trips|True|Separately consider external and special purpose trips not considered by Daysim|
|run_daysim|True|Run the main activity-generation portion of the model|
|run_summaries|True|Produce summaries after the model run has finished.|
|include_av|False|Option to include AV mode.|
|include_tnc|True|Option to include TNC mode [TNCs (if available) are AVs]|
|include_tnc_to_transit|False|Option to allow AV to transit path type|
|include_knr_to_transit|False|Option to include kiss and ride to transit|
|include_delivery|False||
|add_distance_pricing|False||
|distance_rate_dict|{'md': 8.5, 'ev': 8.5, 'am': 13.5, 'ni': 8.5, 'pm': 13.5}||
|run_integrated|False||
|should_build_shadow_price|False|Option to build shadow prices|
|delete_banks|False|Option to delete banks at the end of the model run|

-----
### ----> Next Step: [Run](https://github.com/RSGInc/PierceCast/wiki/Running-Soundcast)