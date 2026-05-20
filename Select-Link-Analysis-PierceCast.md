# Select Link Analysis PierceCast

## Select Link Analysis in PierceCast

From the model shell, activate the PierceCast environment before running:

- `conda activate model_py311`

This page documents the current Select Link Analysis (SLA) workflow implemented in the codebase and configuration files.

---

## Running select link analysis with a new model run

To run SLA as part of a normal PierceCast model run:

1. In `configuration/input_configuration.toml`, set:

   ```toml
   run_select_link_analysis = true
   ```

2. In `configuration/emme_configuration.toml`, define link selections in `[select_link]`.

   Current canonical format is a TOML table where keys are suffixes and values are select expressions:

   ```toml
   [select_link]
   "1" = "@slink_id=1"
   "2" = "@slink_id=2"
   ```

   - Each key (`"1"`, `"2"`, etc.) is used as the output suffix.
   - Each value is the EMME link selection expression used for path-based traffic analysis.

3. In `configuration/emme_configuration.toml`, specify time periods with `select_link_tods`:

   ```toml
   select_link_tods = ['5to6', '6to7', '7to8', '8to9', '9to10', '10to14', '14to15', '15to16', '16to17', '17to18', '18to20', '20to5']
   ```

4. Configure all other normal run settings as needed.

5. Run PierceCast:

   - `python run_piercecast.py`

6. SLA results are written to `outputs/sla_results`.

---

## Running select link analysis with an existing model run

Use this mode when you already have model outputs and want to run SLA only.

1. Keep existing `Banks`, `Projects`, `outputs`, and `working` directories from the target run.

2. In `configuration/input_configuration.toml`, set model procedures to skip full rerun, and enable SLA:

   ```toml
   run_accessibility_calcs = false
   run_setup_emme_project_folders = false
   run_setup_emme_bank_folders = false
   run_copy_scenario_inputs = false
   run_import_networks = false
   run_skims_and_paths_free_flow = false
   run_skims_and_paths = false
   run_truck_model = false
   run_supplemental_trips = false
   run_daysim = false
   run_daysim_popsampler = false
   run_summaries = false
   run_select_link_analysis = true
   ```

3. Set `[select_link]` and `select_link_tods` in `configuration/emme_configuration.toml`.

4. Run PierceCast:

   - `python run_piercecast.py`

5. SLA results are written to `outputs/sla_results`.

> Note: This workflow assumes your existing run already includes the network attributes required by your select expressions (for example `@slink_id`).

---

## Results

### In TOD EMME databanks

For each configured suffix and highway class, SLA creates/updates:

1. Link selected flow attributes: `@sl_{veh_class}_{suffix}`
2. Turn selected flow attributes: `@psl_{veh_class}_{suffix}`
3. Selected demand matrices: `seldem_{veh_class}_{suffix}`
4. Total selected vehicles:
   - Links: `@sl_tveh_{suffix}`
   - Turns: `@psl_tveh_{suffix}`

### In `outputs/sla_results`

1. `link_results_{tod}.csv`
   - Link-level selected flows by time period.
   - Includes SLA attributes and link identifiers.

2. `{tod}.h5`
   - HDF5 container with group `SELDEM`.
   - Includes `indices` and all `seldem_*` selected demand matrices for that TOD.

3. `daily_network.csv`
   - Daily-bank link-level SLA attributes after TOD aggregation.

### In Daily bank

After TOD runs complete, SLA aggregates selected demand and selected-flow attributes into the Daily bank and publishes the updated Daily network.

---

### No results in `outputs/sla_results`

Check the following:

- `run_select_link_analysis = true` in `configuration/input_configuration.toml`
- `[select_link]` is defined in `configuration/emme_configuration.toml`
- `select_link_tods` contains valid TOD project names
- PierceCast run has access to required EMME projects and banks for selected TODs

### Select expressions return no flow

If a suffix produces all zeros, verify that the expression (for example `@slink_id=1`) matches coded network attributes in the run’s banks/projects.

---

## Notes on current configuration style

- Current PierceCast uses TOML config files under `configuration/`.
- Older references to `input_configuration.py` and `emme_configuration.py` are legacy and should be interpreted as `configuration/input_configuration.toml` and `configuration/emme_configuration.toml`.