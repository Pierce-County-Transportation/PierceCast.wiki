## Running PierceCast
Before running a PierceCast run clone the PierceCast repository and follow the instructions on [PierceCast Installation](https://github.com/Pierce-County-Transportation/PierceCast/wiki/PierceCast-Install) and [PierceCast Setup](https://github.com/Pierce-County-Transportation/PierceCast/wiki/Setup). Please contact Pierce County staff for access to landuse and network input files.

### Running with UV (Recommended)
If using [uv](https://github.com/psrc/soundcast/wiki/Soundcast-Install#option-1-uv-preferred), open a command prompt, navigate to the location of the uv project directory, and activate the environment.

<img width="705" height="236" alt="image" src="https://github.com/user-attachments/assets/90b57356-cbb5-4405-bfdd-1a4c82b60249" />

If properly activated, you should see (soundcast-env) at the beginning of the command prompt. 

### Running with Anaconda
From the Emme Shell, start the virtual environment:
`activate model_py3`

Next to the cursor, you should see "(model_py3)" indicating your virtual environment is active. To start a new run:
`python run_soundcast.py`

Sit back and relax. Run times are about 17 hours on Pierce County servers. 

To run a single assignment in PierceCast model please follow th instructions on [Running PierceCast Single Assignment](https://github.com/Pierce-County-Transportation/PierceCast/wiki/Running-PierceCast-Single-Assignment)

To run a select link analysis in PierceCast model please follow the instructions on [Select Link Analysis in PierceCast](https://github.com/Pierce-County-Transportation/PierceCast/wiki/Select-Link-Analysis-PierceCast).

----
### Next Step: [Interpret Results](https://github.com/Pierce-County-Transportation/PierceCast/wiki/Model-Results)