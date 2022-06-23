Date: 2022-06-02

Attendees:
`Nagendra (RSG)`, 
`Garth, Aaron (DKS)`, 
`Gary, Neil (Pierce County)`

**Action Items**
> - Nagendra\Garth to add background for PierceCast and DTA model in the design memo
> - Garth to add DTA development risks and assumptions in the design memo
> - DKS to find out if there is record capability in Emme\Dynameq
> - DKS to figure out how to go from 1-hour demand to 15-mins profile
> - DKS to talk with INRO|Bentley about using 2050 scenario to have consistent network
> - Gary\Neil to forward shapefile with signals

## DTA Model
**Design Memo**
- County suggested to define risks so that the county is aware. Garth to add some assumptions laid out. This is for the purpose of memorialization. Will include in the memo. 
- County suggested to add a bigger story for both ABM and DTA design. RSG and DKS to do.

**Development Process**
- Want model handoff quickly, a prototype to get some experience before waiting for the full model. Doesn't need to be in the document but will be good to know.
- Subarea to Dynamaq conversion - what about replicability of this step? mostly OD table conversion. 
- Two types of changes - demand and network. is there record capability? DKS will find out.
- Desire to have a master network. Aaron (DKS) to talk with INRO to see if we should start with 2050 scenario, so that all is consistent?
Garth suggested to document the process as we go through. 
- Cutout for calibration and validation - useful for troubleshooting due to shorter runtime. Coding perspective, they could be easily applied to bigger\universe model. This will give us proof of concept. The process will be interactive. Once smaller area is nailed down. Will come up with series of steps. DKS will support qa/qc.
- 15mins demand profile - plan to use factoring process. Start from hourly matrix and factor on origin side and mostly at gateways. Can we use resident model disaggregated time outputs? Other demand would somehow be disaggregated to 15-mins from 1-hour. DKS to explore.

**Data**
- Only 60% of signals are geocoded. some logic? need data? gis file with signal. data will be helpful for spot checks. County to forward.
- Non-signal controls - can be scripted. 
