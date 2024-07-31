A data pipeline is a process through which data is processed. OCEAN was developed to make this process simple and intuitive, however an understanding of the progression of data throughout the program is required for its safe and effective operation.

## Program Structure

### Core Components

- **Encounter**: Represents a short period during which passive acoustic recordings are made for a specific marine animal species.
- **Recording**: Represents a single event of acoustic recording within an Encounter.
- **Selection**: Represents a short clip within a Recording where a significant acoustic event occurs.

```mermaid
erDiagram
    ENCOUNTER ||--o{ RECORDING : has
    RECORDING ||--o{ SELECTION : has
```

### Encounter

An Encounter is defined as a specific period where recordings are taken for a particular species. Each Encounter has the following fields:

_**Note: Bold and italicised field names identify unique data requirements. If more than one field are as such, then together they must be unique.**_
|Field|Integrity|Description|
|---|---|---
|Encounter Name|Unique within group|Unique identifier for the Encounter (may not be unique across different years or organisations).|
|Location|Unique within group|General location of the Encounter (e.g., country, sea, or ocean).|
|Species|Unique within group|Target species for the Encounter.|
|Cruise|Optional|Identifier for the cruise or land station where the Encounter was made.|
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
|Selection Table fields|Metadata fields from the Selection's row in the Selection Table.|
|Contour Statistics calculations|Calculations made for the Selection upon uploading a Contour File.|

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