
Date: 2022-11-16

Attendees:
`Nagendra, Aditya (RSG)`, 

`Gary, Neil (Pierce County)`

## PierceCast Model
* **JBLM trips** - Aditya found the issue for why PierceCast has lower trips than SoundCast. It was related to an input file not updated for external stations in PierceCast. Aditya will fix.
* **land use data** - Pierce County provided an updated land use data for a few parcels. Aditya to update in the parcel file input to the model.
* **Survey data processing** - fixed some issues in newly weighted survey processing. Now, comparing the old and new survey datasets.
* **Traffic count validation** - generated validation summaries for SoundCast and PierceCast. Aditya to re-run PierceCast with all other input updates (e.g., SeaTac, land use data, JBLM fix).
* **Model runtime** - looked at runtime comparisons of soundcast, bkrcast, and piercecast on different machines. Pierce county machine is faster for DaySim and other steps but is slower in assignments. PierceCast is taking more feedback loops to converge. Also, assignment in the second loop is taking significantly longer than other loops. Aditya to forward RSG's Emme version and runtime summary to Gary. Will look into the convergence issue. If needed, we can aggregate off-peak periods to reduce number of time periods.
* **Documentation** - RSG will document all the updates and fixes in the project report. Will transferring future SoundCast updates to PierceCast.

