## Select Link Analysis in PierceCast
From the Emme Shell, start the virtual environment:
`conda activate model_py3` or `activate model_py3`

Next to the cursor, you should see "(model_py3)" indicating your virtual environment is active.

### Running select link analysis with a new model run

To run a select link analysis with a new model run:
1.	Set the parameter “run_select_link_analysis” in “input_configuration.py” script to True.
2.	Specify the link selection criteria through “select_link” parameter in “emme_configuration.py”. The “select_link” parameter allows you to perform multiple select link analysis.
    a.	If performing only single select link analysis then specify only one expression. For. e.g. 

       `select_link = [{"expression": "link=83730,83928 or link=83928,83730", "suffix": "1"}]`

       will allow you to select link pairs 83730-83928 and link=83928-83730.
    b.	if performing multiple select link analysis then specify multiple expressions. For e.g.

        `select_link = [{"expression": "link=83730,83928 or link=83928,83730", "suffix": "1"}, {"expression": "link=58160,60436", "suffix": "2"}]`

       will allow you to perform two select link analysis. For first analysis the link pairs 83730-83928 and 83928-83730 are selected, and for second analysis link pair 58160-60436 is selected.
3.	Specify the time of day to be used to perform select link analysis. This can be done by updating the parameter ‘select_link_tods’ in “emme_configuration.py” script. The default is set to all time periods available in the PierceCast model, any number of time of days can be specified.
4.	Update the other parameters in the input_configuration.py script that are required to run the PierceCast model.
5.	Run the PierceCast model.
6.	The results from select link analysis will be exported to ‘outputs/sla_results’


### Running select link analysis with an old model run
To run a select link analysis with an existing model run:
1.	Copy and replace the existing PierceCast setup with the latest PierceCast setup. This should not replace the “Banks”, “outputs”, “projects”, and “working” directories and its’ content.
2.	Set the parameters in the “input_configuration.py” script as follow:

    | Parameter | Value |
	| --------- | ----- |
	|run_accessibility_calcs | False|
    |run_setup_emme_project_folders | False|
    |run_setup_emme_bank_filders | False|
    |run_copy_scenario_inputs | False|
    |run_import_networks | False|
    |run_skims_and_paths_free_flow | False|
    |run_skims_and_paths | False|
    |run_truck_model | False|
    |run_supplemental_trips | False|
    |run_daysim | False|
    |run_daysim_popsampler | False|
    |run_summaries | False|
    |run_select_link_analysis | **True**|
	
3.	Specify the link selection criteria through “select_link” parameter in “emme_configuration.py”. Please see the details in the step 2. of “run a select link analysis with a new model run” above.
4.	Specify the time of day to be used to perform select link analysis through “select_link_tods” parameter in “emme_configuration.py” script.
5.	Run the PierceCast model.
6.	The results from select link analysis will be exported to ‘outputs/sla_results’

### Results

In time of day emme databank for which the select link analysis is carried out the results are stored in databank as follows:
1.	The select link flows are saved in link variables ‘@sl_\{veh_class}_\{suffix}’ where veh_class are the highway vehicle modes (sov_inc1, sov_inc2, etc..) and suffix is the suffix provided with the expression in the parameter “select_link” in “emme_confiugration.py”
2.	The selected turn volumes are saved in turn variables ‘@psl_\{veh_class}_\{suffix}’.
3.	The selected OD demand is stored in variable ‘seldem_\{veh_class}_\{suffix}’.

In the “outputs/sla_results” the results are stored as follows:
1.	The csv files “link_results_\{tod}.csv” where “tod” is the time of day for which select link analysis is performed will have link flows by link id (pairs). The flows are labeled in the same naming convention as the one in emme databank i.e. ‘@sl_\{veh_class}_\{suffix}’.
2.	The h5 file “{tod}.h5” will contain the OD matrix of selected demand and uses the same naming convention as emme databank i.e ‘seldem_\{veh_class}_\{suffix}’.
