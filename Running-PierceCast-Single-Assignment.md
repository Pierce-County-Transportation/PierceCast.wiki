## Running Single Assignment in PierceCast
From the Emme Shell, start the virtual environment:
`conda activate model_py3` or `activate model_py3`

Next to the cursor, you should see "(model_py3)" indicating your virtual environment is active.

### Single assignment for all periods
To just run assignment for all the time periods run the following command after replacing the *iter_num* with a value of 1 and *model_year* with the specific model run year:

`python scripts\skimming\SkimsAndPaths.py *iter_num* *model_year*`

*Example command for model year 2044*:

`python scripts\skimming\SkimsAndPaths.py 1 2044`

### Single assignment for 7to8 time period
PierceCast, at the moment, will only allow assignment for one of the two time periods: **7to8** and **17to18**.
To run assignment for **7to8** time period first update the values of the following parameters in the *emme_configuration.py* file:

* *[parallel_instances](https://github.com/Pierce-County-Transportation/PierceCast/blob/5772b895397a173cc7feb9cb6685adc1ec072b8f/emme_configuration.py#L10)*: Change the value from 12 (default) to 1.
* *[transit_tod_list](https://github.com/Pierce-County-Transportation/PierceCast/blob/5772b895397a173cc7feb9cb6685adc1ec072b8f/emme_configuration.py#L47)*: Change the default list to `['7to8']`.
* *[tods](https://github.com/Pierce-County-Transportation/PierceCast/blob/5772b895397a173cc7feb9cb6685adc1ec072b8f/emme_configuration.py#L85)*: Change the default list to `['7to8']`.
* *[distance_skim_tod](https://github.com/Pierce-County-Transportation/PierceCast/blob/5772b895397a173cc7feb9cb6685adc1ec072b8f/emme_configuration.py#L95)*: Change the default list to `['7to8']`.
* *[generalized_cost_tod](https://github.com/Pierce-County-Transportation/PierceCast/blob/5772b895397a173cc7feb9cb6685adc1ec072b8f/emme_configuration.py#L96)*: Change the default list to `['7to8']`.
* *[transit_skim_tod](https://github.com/Pierce-County-Transportation/PierceCast/blob/5772b895397a173cc7feb9cb6685adc1ec072b8f/emme_configuration.py#L104)*: Change the default list to `['7to8']`.

Once the parameters are updated and the file is saved run the following command after replacing the *iter_num* with a value of 1 and *model_year* with the specific model run year:

`python scripts\skimming\SkimsAndPaths.py *iter_num* *model_year*`

*Example command for model year 2044*:

`python scripts\skimming\SkimsAndPaths.py 1 2044` 
