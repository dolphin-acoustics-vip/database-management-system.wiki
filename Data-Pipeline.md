## Program Structure
A data pipeline is a process through which data is processed. OCEAN was developed to make this process simple and intuitive, however an understanding of the progression of data throughout the program is required for its safe and effective operation.


### Core Components

- **Encounter**: Represents a short period during which passive acoustic recordings are made for a specific marine animal species.
- **Recording**: Represents a single event of acoustic recording within an Encounter.
- **Selection**: Represents a short clip within a Recording where a significant acoustic event occurs.

```mermaid
erDiagram
    ENCOUNTER ||--o{ RECORDING : has
    RECORDING ||--o{ SELECTION : has
```

### Support Components
Elements of the data pipeline that are required to support the [core components](). These largely include categorical data that are managed by administrators.

#### Data Source
Information on which individual or organisation is responsible for provisions of other data.

|Field|Description|
|---|---|
|Name*|Person or oganisation name/identifier|
|Phone Number 1|Phone number|
|Phone Number 2|Secondary phone number|
|Email 1*|Email|
|Email 2|Secondary email|
|Address|Organisation address (do **not** user for personal addresses)|
|Notes|Additional information on the organisation or person|
|Data Source Type*|Dropdown select *Person* or *Organisation* to describe the kind of data source|

*\* Mandatory field*

>Warning: data stored in this table **must** only include personal information to the extent that it is already available on the public domain. Under no circumstance should private data be stored here.

#### Recording Platform
Information on the method used to make a recordings.

|Field|Description|
|---|---|
|Name*|Name of the recording method|

*\* Mandatory field*

#### Species
Information on the species that recordings are taken of.

|Field|Description|
|---|---|
|Scientific Name|The species' scientific name|
|Genus|The species' genus|
|Common Name|The species' common name|




### Encounter

An *encounter* is defined as a specific period where recordings are taken for a particular species. Each encounter has the following fields and integrity requirements:

|Field|Integrity|Description|
|---|---|---
|Encounter Name|Unique within group|Unique identifier for the encounter (may not be unique across different years or organisations).|
|Location|Unique within group|General location of the Encounter (e.g., country, sea, or ocean).|
|Species|Unique within group|Target species for the Encounter.|
|Project|Unique within group|Identifier for the project, cruise or land station where the encounter was made.|
|File Timezone|Required|The timezone in which the metadata of recordings in the encounter are stored (usually GMT).|
|Local Timezone|Required|The timezone in which the encounter was made (usually some offset from GMT)|
|GPS Coordinates|Optional|Specific location details.|
|Recording Platform|Optional|Method used for recording.|
|Data Source|Optional|Origin of the data (person or organisation).|

### Recording

A Recording is a single event of acoustic recording within an Encounter. Each Recording has the following fields:

|Field|Integrity|Description|
|---|---|---|
|Encounter|Unique within group|The Encounter item to which the Recording belongs (i.e. the Recording was made during this Encounter).|
|Start Time|Unique within group|A date and time which identifies the start of the recording.|


Recordings also include the following files:

|File|Formats|Description|
|---|---|---|
|Recording File|.wav|The audio file of the Recording.|
|Selection Table|.txt or .csv in TSV or CSV|Metadata table for the Recording's Selections.|

### Selection

A Selection is a short audio clip within a Recording where a significant event occurs. Each Selection has the following fields

|Field|Integrity|Description|
|---|---|---|
|Recording|Unique within group|The Recording to which the Selection belongs.|
|Selection Number|Unique within group|Unique identifier for the Selection.|
|Selection Table fields|Automatically populated|Metadata fields from the Selection's row in the Selection Table.|
|Contour Statistics calculations|Automatically populated|Calculations made for the Selection upon uploading a Contour File.|

Selections also include the following files:

|File|Formats|Description|
|---|---|---|
|Selection File|.wav|The audio clip of the Selection.|
|Contour File|.csv, .xlsx, .xls, .txt (TSV)|Metadata on the contour trace of the Selection File.|


## File Formats

### Recording File

A passive acoustic audio recording in Waveform Audio File Format (.wav).

### Selection File

An audio clip taken from a Recording File in Waveform Audio File Format (.wav).

### Selection Table

A table containing metadata for all Selection Files. Acceptable formats include Microsoft Excel (.xls, .xlsx), CSV (.csv), or TSV (.txt).

For the Selection Table to be valid, it must include the following columns (only columns marked with * are strictly necessary for import):

|Column Name (Case Sensitive|Description|Data Type|
|---|---|---|
|Selection*|Selection number|Integer|
|View|View description|Text (up to 30 characters)|
|Channel|Channel number|Integer (up to 127)|
|Begin Time (s)|Begin time in seconds|Floating point number|
|End time (s)|End time in seconds|Floating point number|
|Low Freq (Hz)|Low frequency in Hertz|Floating point number|
|High Freq (Hz)|High frequency in Hertz|Floating point number|
|Delta Time (s)|Duration in seconds|Floating point number|
|Delta Freq (Hz)|Frequency range in Hertz|Floating point number|
|Average Power Density (db FS/Hz)|Average power density in decibels relative to the full scale per Hertz|Floating point number|
|Annotation*|Spectrogram traceability estimate ('Y' for yes, 'M' for maybe, 'N' no)|Text (up to 30 characters)|

**Note:** the Annotation column is usually generated manually during the Selection File extraction, so may not exactly fit into the 'Y', 'M', 'N' categories. Lowercase values are automatically mapped to their uppercase counterparts, and any foreign values are mapped to 'M' for maybe.

### Contour File

A Contour File contains metadata for the trace of a Selection File in CSV (.csv) format. Each row represents an interval in the trace of a Selection File. This file is used to produce a number of calculations known as Contour Statistics. All columns listed below are required, and the column names must match exactly as written.

|Column Name (Case Sensitive|Description|Data Type|
|---|---|---|
|Time [ms]|The time of each data point in milliseconds|Integer|
|Peak Frequency [Hz]|Contour peak frequency value at a data point|Floating point number|
|Duty Cycle|Duty cycle|Floating point number|
|Energy|Energy|Floating point number|
|WindowRMS| Window root mean square|Floating point number|

### CTR File

A CTR file is generated by OCEAN upon the upload of a Contour File in a custom file format (.ctr). This file format is derived from a Matlab ([.mat((https://www.mathworks.com/help/matlab/ref/matlab.io.matfile.html)) file format.

The CTR file contains the following variables:

|Variable|Description|Data Type|
|---|---|---|
|`freqContour`|A list of all `Peak Frequency` values from the Contour File|Array of floating point numbers|
|`tempres`|The most common difference between `Time` values from the Contour File|Floating point number|
|`ctrlength`|The length of the contour based on the `tempres` multiplied by the number of data points in the Contour File|Floating point number|


### Contour Statistics

Contour Statistics are automatically calculated when Contour Files are uploaded to a recording in OCEAN. This file will include contour stats for only selections that have been traced.

All of the following calculations are used to generate the Contour Statistics report. Each calculation is based on data from a single Contour File where each row contains a `Time`, `Peak Frequency`, and `Duty Cycle`. The table below lists the variables, their descriptions, and the logic used to calculate them.

|Variable|Description|Logic|
|---|---|---|
|`FREQMAX`|Maximum frequency|The highest `Peak Frequency` value|
|`FREQMIN`|Minimum frequency|The lowest `Peak Frequency` value|
|`DURATION`|Contour duration|The last minus the first `Time` value, divided by 1000|
|`FREQBEG`|Begin frequency|The first `Peak Frequency` value|
|`FREQEND`|End frequency|The last `Peak Frequency` value|
|`FREQRANGE`|Frequency range|The last minus the first `Peak Frequency` value|
|`DCMEAN`|Duty cycle mean|The mean of all `Duty Cycle` values|
|`DCSTDDEV`|Duty cycle standard deviation|The standard deviation of all `Duty Cycle` values|
|`FREQMEAN`|Frequency mean|The mean of all `Peak Frequency` values|
|`FREQSTDDEV`|Frequency standard deviation|The standard deviation of all `Peak Frequency` value|
|`FREQMEDIAN`|Frequency median|The median of all `Peak Frequency` values|
|`FREQCENTER`|Frequency center|The mean of the maximum and minimum `Peak Frequency` values|
|`FREQRELBW`|Frequency relative bandwidth|The `FREQRANGE` divided by the `FREQCENTER`|
|`FREQMAXMINRATIO`|Maximum to minimum frequency ratio|The `FREQMAX` divided by the `FREQMIN`|
|`FREQBEGENDRATIO`|Begin to end frequency ratio|The `FREQBEG` divided by the `FREQEND`|
|`FREQQUARTER1`|Frequency at the first quarter|The `Peak Frequency` value at the first quarter mark|
|`FREQQUARTER2`|Frequency at the second quarter|The `Peak Frequency` value at the second quarter mark|
|`FREQQUARTER3`|Frequency at the third quarter|The `Peak Frequency` value at the third quarter mark|
|`FREQSPREAD`|Frequency spread|The third quartile minus the first quartile of the `Peak Frequency` (NOT `FREQQUARTER3 - FREQQUARTER1`)|
|`DCQUARTER1MEAN`|Duty cycle first quarter mean|The mean of all the values in the first quarter of `Duty Cycle` values|
|`DCQUARTER2MEAN`|Duty cycle second quarter mean|The mean of all values in the second quarter of `Duty Cycle` values|
|`DCQUARTER3MEAN`|Duty cycle third quarter mean|The mean of all values in the third quarter of `Duty Cycle` values|
|`DCQUARTER4MEAN`|Duty cycle fourth quarter mean|The mean of all values in the fourth quarter of `Duty Cycle` values|
|`FREQCOFM`|Coefficient of frequency modulation|The sum of the absolute differences between consecutive `Peak Frequency` values excluding the first three elements, divided by 10000|
|`FREQSTEPUP`|Number of frequency step-ups|The number of times `Peak Frequency` increases (does not count two increases next to each other)|
|`FREQSTEPDOWN`|Number of frequency step-downs|The number of times `Peak Frequency` decreases (does not count two decreases next to each other)|
|`FREQNUMSTEPS`|Number of frequency steps|The `FREQSTEPUP` plus the `FREQSTEPDOWN`|
|`FREQSLOPEMEAN`|The mean of the frequency slope|The sum of all `Peak Frequency` differences (both increase and decrease) divided by the total number of `Peak Frequency` values|
|`FREQABSSLOPEMEAN`|The mean of the absolute frequency slope|The sum of all `Peak Frequency` differences (both increase and decrease as absolute positives) divided by the total number of `Peak Frequency` values|
|`FREQPOSSLOPEMEAN`|The mean of the positive frequency slope|The sum of all positive `Peak Frequency` step differences divided by the total number of positive `Peak Frequency` changes (or zero if no upward slope)|
|`FREQNEGSLOPEMEAN`|The mean of the negative frequency slope|The sum of all negative `Peak Frequency` step differences divided by the total number of negative `Peak Frequency` changes (or zero if no downward slope)|
|`FREQSLOPERATIO`|The frequency positive to negative slope ratio|The `FREQPOSSLOPEMEAN` divided by the `FREQNEGSLOPEMEAN` (or zero if no `FREQNEGSLOPEMEAN`)|


For the following calculations the concept of a `Slope` is based on three values: 0 (DOWN), 1 (FLAT), and 2 (UP), where DOWN, FLAT, and UP are assigned depending on the direction of `Peak Frequency` from one row to the next. Each row except for the first has a `Slope`.

|Variable|Description|Logic|
|---|---|---|
|`FREQBEGSWEEP`|Frequency begin sweep|The average of the first three existing `Slope` values|
|`FREQBEGUP`|Frequency begin up|True/False whether `FREQBEGSWEEP` is UP|
|`FREQBEGDWN`|Frequency begin down|True/False whether `FREQBEGSWEEP` is DOWN|
|`FREQENDSWEEP`|Frequency end sweep|The average of the last three slope values|
|`FREQENDUP`|Frequency end up|True/False whether `FREQENDSWEEP` is UP|
|`FREQENDDWN`|Frequency end down|True/False whether `FREQENDSWEEP` is DOWN|

For the following calculations, a `Sweep` is calculated for all Rows except for the first and last. A `Sweep` can take the values of 0 (DOWN), 1 (FLAT), or 2 (UP). The calculation of `Sweep` for each row considers the `Slope` from the previous row `Peak Frequency` to the current row `Peak Frequency`, as well as the `Slope` from the current row `Peak Frequency` to the next row `Peak Frequency`. 

`Slope` combinations of UP-FLAT, FLAT-UP, and UP-UP, result in a `Sweep` of UP. `Slope` combinations of DOWN-FLAT, FLAT-DOWN, and DOWN-DOWN, result in a `Sweep` of DOWN. The `Slope` combination FLAT-FLAT results in a `Sweep` of FLAT. The `Slope` combination of UP-DOWN or DOWN-UP result in a `Sweep` of the previous `Sweep value.

**Note:** an issue with the legacy Java code meant that the very last Row has a `Sweep` of DOWN (realistically it should be left without a value as there is no next Row to calculate the `Slope` for).

|Variable|Description|Logic|
|---|---|---|
|`NUMSWEEPSUPDWN`|Number of UP-DOWN sweeps|The number of consecutive UP-DOWN `Sweep` pairs there are|
|`NUMSWEEPSDWNUP`|Number of DOWN-UP sweeps|The number of consecutive DOWN-UP `Sweep` pairs there are|
|`NUMSWEEPSUPFLAT`|Number of UP-FLAT sweeps|The number of consecutive UP-FLAT `Sweep` pairs there are|
|`NUMSWEEPSDWNFLAT`|Number of DOWN-FLAT sweeps|The number of consecutive DOWN-FLAT `Sweep` pairs there are|
|`NUMSWEEPSFLATUP`|Number of FLAT-UP sweeps|The number of consecutive FLAT-UP `Sweep` pairs there are|
|`NUMSWEEPSFLATDWN`|Number of FLAT-DOWN sweeps|The number of consecutive FLAT-DOWN `Sweep` pairs there are|
|`FREQSWEEPUPPERCENT`|Percentage of UP sweeps|Represents the percentage of intervals where the frequency sweep direction was UP. This is calculated as the proportion of intervals where the frequency increased, out of the total intervals where a sweep was detected.|
|`FREQSWEEPDWNPERCENT`|Percentage of DOWN sweeps|Represents the percentage of intervals where the frequency sweep direction was DOWN. This is calculated as the proportion of intervals where the frequency decreased, out of the total intervals where a sweep was detected.|
|`FREQSWEEPFLATPERCENT`|Percentage of FLAT sweeps|Represents the percentage of intervals where the frequency sweep direction was FLAT. This is calculated as the proportion of intervals where the frequency remained constant, out of the total intervals where a sweep was detected.|

**Note:** flawed logic exists in `FREQSWEEPUPPERCENT`, `FREQSWEEPDWNPERCENT`, and `FREQSWEEPFLATPERCENT`. This is because `FREQSWEEPUPPERCENT`, `FREQSWEEPDWNPERCENT` and `FREQSWEEPFLATPERCENT` all include iterations where the sweep is FLAT. The percentage for each are then calculated as a proportion of `FREQSWEEPUPPERCENT + FREQSWEEPDWNPERCENT + FREQSWEEPFLATPERCENT` to prevent percentages greater than 100.

For the following calculations the concept of an inflection deviates from that which is mathematically correct. To maintain legacy systems this idea was kept in OCEAN. An inflection occurs whenever an upward or downward trend in the `Sweep` values are broken (i.e., UP switches to DOWN or DOWN switches to UP). A FLAT `Sweep` maintaines the previous trend. For example, UP-FLAT-FLAT-FLAT-UP-UP-UP-FLAT-FLAT-DOWN would have an inflection at the tenth data point.

|Variable|Description|Logic|
|---|---|---|
|`NUMINFLECTIONS`|The number of inflections|The number of times an upward or downward `Sweep` trend is broken|
|`INFLMAXDELTA`|The maximum inflection time delta|The maximum `Time` delta between two consecutive inflection points|
|`INFLMINDELTA`|The minimum inflection time delta|The minimum `Time` delta between two consecutive inflection points|
|`INFLMAXMINDELTA`|The ratio of the inflection maximum to minimum delta|The `INFLMAXDELTA` divided by the `INFLMINDELTA`|
|`INFLMEANDELTA`|The mean of all inflection time deltas|The mean of all `Time` deltas between consecutive inflection points|
|`INFLSTDDEVDELTA`|The standard deviation of all inflection time deltas|The standard deviation of all `Time` deltas between consecutive inflection points|
|`INFLMEDIANDELTA`|The median of all inflection time deltas|The median of all `Time` deltas between consecutive inflection points|
|`INFLDUR`|The ratio of the number of inflections to the contour duration|The `NUMINFLECTIONS` divided by the `DURATION`|
|`STEPDUR`|The ratio of the number of steps to the contour duration|The `NUMSTEPS` divided by the `DURATION`|

