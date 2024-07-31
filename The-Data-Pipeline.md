A data pipeline is a process through which data is processed. OCEAN was developed to make this process simple and intuitive, however an understanding of the progression of data throughout the program is required for its safe and effective operation.

## Program Structure

There are three core components of the data pipeline in this program: the encounter, the recording, and the selection. The relationship between these three components are outlined in the diagram, or in language: an encounter has zero or more recordings, and a recording has zero or more selections.

```mermaid
erDiagram
    ENCOUNTER ||--o{ RECORDING : has
    RECORDING ||--o{ SELECTION : has
```

### Encounter

An Encounter is defined as a short period of time in which a number of passive acoustic recordings are taken on a single species of marine animal. The following data fields are attributed to an Encounter.

_**Note: Bold and italicised field names identify unique data requirements. If more than one field are as such, then together they must be unique.**_
|Field|Description|
|---|---|
|_**Encounter Name**_|The identifier attributed to a said encounter. This ought to be unique however it is said that accross years and different organisations making encounters, duplicate values have arisen.|
|_**Location**_|The approximate location where the encounter was made. This is usually the name of a country, sea or ocean.|
|**Species**|The target species for that encounter.|
|Cruise|The cruise on which the encounter was made. If data is unavailable this may be populated with the land station, other unique information, or simply left blank.|
|GPS Coordinates|More specific location information on the encounter. This may also be left blank.|
|Notes|Additional text-based information on the encounter that did not fit into the predefined fields.|
|Recording Platform|The method of recording used for the encounter.|
|Data Source|The origin of the data, such as a person or organisation.|

### Recording

A Recording is defined as a single event during which a passive acoustic audiotape has been made in an encounter. The following data fields are attributed to a Recording.

_**Note: Bold and italicised field names identify unique data requirements. If more than one field are as such, then together they must be unique.**_
|Field|Description|
|---|---|
|_**Encounter**_|The Encounter item to which the Recording belongs (i.e. the Recording was made during this Encounter).|
|_**Start Time**_|A date and time which identifies the start of the recording.|


Within a Recording are also the following files:

|File|Formats|Description|
|---|---|---|
|Recording File|.wav|The passive acoustic audiotape taken during the Recording|
|Selection Table|.txt or .csv in TSV or CSV|Tabular data containing metadata on the Recording's selections|

### Selection

A Selection is defined as a single short clip during a recording during which an event of significance takes place, such as an acoustic whistle or click. The following data fields are attributed to a Selection.

_**Note: Bold and italicised field names identify unique data requirements. If more than one field are as such, then together they must be unique.**_
|Field|Description|
|---|---|
|_**Recording**_|The Recording item to which the Selection belongs (i.e. the clip was taken from this Recording).|
|_**Selection Number**_|The unique identifier of this selection as an incrementing integer.|
|Selection Table fields|A number of fields taken from this Selection's row in the Selection Table (see here - link TBD)
|Contour Statistics calculations|A number of calculations made for a selection on the upload of a Contour File (see [here](Contour-Statistics))

Within a Selection are also the following files:

|File|Formats|Description|
|---|---|---|
|Selection File|.wav|The short audio clip taken for this Selection.|
|Contour File|.csv in CSV|Tabular data containing metadata on a contour trace of the Selection File.|


## File Formats

### Recording File

A passive acoustic audio recording in waveform audio file format (.wav)

### Selection File

A short clip taken from a Recording File in waveform audio file format (.wav)

### Selection Table

Tabular data containing metadata for all Selection Files in Microsoft Excel Spreadsheet (.xslx or .xls),  Comma Separated Value (.csv), or Tab Separated Value (.txt) formats.

When a Selection Table is imported into OCEAN, all rows are checked for validity and processed. Each row in the Selection Table contains metadata for a single Selection. Each Recording should contain a single Selection Table with entries for all Selections in that Recording. 

For the selection table to be valid, the following columns should be included in any order (note only columns marked with * are strictly necessary for the import to succeed). Datatypes must be strictly adhered to.

|Column Name (Case Sensitive|Descriptionm|Data Type|
|---|---|---|
|Selection*|Selection number|Integer|
|View|View description|Text (up to 30 characters)|
|Channel|Channel number|Integer (up to 127)|
|Begin Time (s)|Begin time in seconds|Floating point number|
|End time (s)|End time in seconds|Floating point number|
|Low Freq (Hz)|Low frequency of the spectrogram in Hertz|Floating point number|
|High Freq (Hz)|High frequency of the spectrogram in Hertz|Floating point number|
|Delta Time (s)|Duration in seconds: End time (s) - Begin time (s)|Floating point number|
|Delta Freq (Hz)|Frequency range in Hertz: High Freq (Hz) - Low Freq (Hz)|Floating point number|
|Average Power Density (db FS/Hz)|Average power density in decibels relative to the full scale per Hertz for the spectrogram|Floating point number|
|Annotation*|An estimate for whether the spectrogram is traceable, either 'Y' or 'y' for yes, 'M' or 'm' for maybe, 'N' or 'n' for no; any values that fall outside of these categories are assigned 'M' for maybe|Text (up to 30 characters)|


