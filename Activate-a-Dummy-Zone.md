## Using `soundcast_to_piercecast_scripts` to Activate a Dummy Zone

The SoundCast-to-PierceCast conversion is **crosswalk-driven**. PierceCast uses crosswalks to translate SoundCast zones and parcels into the PierceCast zone system. Because of this, activating a dummy zone is primarily achieved by:

1. **Updating the crosswalks to include the dummy zone**, and  
2. **Rerunning the conversion scripts** in `soundcast_to_piercecast_scripts`.

Once completed, the updates automatically propagate into database tables and zone-based model inputs.

---

### When to Use This Workflow

Use this approach when:

- The dummy zone already exists in the PierceCast zone system and network
- The zone is currently not receiving demand (not mapped in crosswalks)

If the zone does not exist in the geometry/network, you must first add it before using this workflow.

---

### Ensure Network Connectivity (Before Running Scripts)

A zone must be connected to the transportation network before activating it via crosswalks.

Check:

- A valid **centroid**
- At least one **centroid connector**
- Connector attaches to a valid network node

If missing:

1. Add or fix connectors in the network-builder source  
2. Rebuild network inputs  
3. Validate connectivity (pathing works)  

> Without proper connectivity, the zone may receive demand through crosswalks but will not function correctly in model assignment or skimming.

---

### Key Crosswalk Files

The following files control how zones and parcels are mapped:

```

soundcast_to_piercecast_scripts/data/psrctaz_pctaz.csv
soundcast_to_piercecast_scripts/data/psrcprcl_pctaz.csv

````

#### 1) TAZ Crosswalk (`psrctaz_pctaz.csv`)

Maps SoundCast TAZs → PierceCast TAZs

```csv
taz_pc,taz_psrc,pctshare
1701,3159,1.00
````

#### 2) Parcel Crosswalk (`psrcprcl_pctaz.csv`)

Maps parcels → PierceCast TAZs

```csv
TAZ_PC,ParcelID
1701,352766
1701,807400
```

***

### Step-by-Step Workflow

#### Step 1 — Update Crosswalks to Include the Dummy Zone

* Add the dummy zone ID (`taz_pc`) to both crosswalk files
* Assign:
  * Appropriate `pctshare` values in `psrctaz_pctaz.csv`
  * Relevant parcels in `psrcprcl_pctaz.csv`

**Goal:** Ensure the dummy zone receives:

* TAZ-level mapping (from SoundCast zones)
* Parcel-level mapping (land use and demand)

***

#### Step 2 — Verify Script Paths

Before running scripts, check that paths are correct in:

```
soundcast_to_piercecast_scripts/psrc2pc_db_inputs.py
```

Ensure it points to:

* Updated crosswalk files
* Correct input database
* Correct output location

***

#### Step 3 — Run Conversion Script

From the PierceCast environment:

```bash
conda activate <piercecast_env>
cd <PierceCast>/soundcast_to_piercecast_scripts
python psrc2pc_db_inputs.py
```

If your workflow uses additional scripts in this folder (for parcels, households, fares, etc.), rerun those as well to keep all inputs consistent.

***

### Step 4 — Update Configuration for Zone Limits

After activating a dummy zone, ensure the maximum allowed zone count reflects the updated system.

Update:

```
configuration/emme_configuration.toml
```

Set:

```toml
MAX_PIERCECOUNTY_TAZ = <max_zone_id_or_count>
```

* Default value: `1658`
* Update this to the **maximum active zone number in Pierce County**

> This ensures the model correctly recognizes the expanded set of active zones during network and assignment steps.

***

### What Gets Updated Automatically

After running the conversion scripts, the crosswalk changes propagate to:

#### 1) Database Tables

* `psrc_zones`
* `taz_geography`
* `special_generators`

***

#### 2) Scenario Land Use Inputs

* `hh_and_persons.h5` → updates `hhtaz`
* `parcels_urbansim.txt` → updates `taz_p`

This ensures the zone receives:

* Households
* Parcels
* Employment and other land use attributes

***

#### 3) Transit Fare Zones (if applicable)

* `transit_fare_zones.grt`

***

### Why This Activates a Dummy Zone

A dummy zone is inactive because it is not mapped in the crosswalk and therefore:

* Does not appear correctly in database tables
* Does not receive parcels or households
* Does not participate in model calculations

By adding it to the crosswalk and rerunning the scripts, the zone:

* Appears in zone-based tables
* Receives parcel and household assignments
* Becomes part of the active modeling system

***

### Validation Checklist

After running the scripts, verify:

#### Database

* [ ] Zone exists in `psrc_zones`
* [ ] Zone appears in `taz_geography`
* [ ] Zone is included in `special_generators` (if applicable)

#### Scenario Inputs

* [ ] Zone appears in `hh_and_persons.h5` (`hhtaz`)
* [ ] Zone appears in `parcels_urbansim.txt` (`taz_p`)

#### Network / Transit (if applicable)

* [ ] Zone appears in `transit_fare_zones.grt`

***

### Common Pitfalls

**Crosswalk updated in only one file**

* Always update both:
  * `psrctaz_pctaz.csv`
  * `psrcprcl_pctaz.csv`

**Script paths incorrect**

* Verify input/output paths in `psrc2pc_db_inputs.py`

**Not rerunning all relevant scripts**

* If your workflow includes additional conversion scripts, rerun them

**Zone still has no demand**

* Check parcel assignments
* Check household assignments
* Verify crosswalk shares are not zero

**Model errors due to zone limits**

* Ensure `MAX_PIERCECOUNTY_TAZ` is updated in `emme_configuration.toml`

***

### Recommended Practice

If the zone already exists in PierceCast:

> **Always activate it through the crosswalk first**, then rerun the conversion scripts.

This ensures consistent propagation into:

* Database tables
* Scenario land use inputs
* Zone-based model inputs

```
