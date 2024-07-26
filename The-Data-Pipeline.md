A data pipeline is a process through which data is processed. OCEAN was developed to make this process simple and intuitive, however an understanding of the progression of data throughout the program is required for its safe and effective operation.

There are four levels of access permissions. Instructions specific to each role are found by folloing their respective pages:
* View only (permission to access all data, but not to insert, update, or delete it)
* General user (permission to access all data, and complete some necessary insert, update, and delete operations
* Database administrator (permission to access, insert, update, and delete data in current or archive mode)
* System administrator (permission to access, insert, update, and delete data in current or archive mode, and manage users)

## Program Structure

There are three core components of the data pipeline in this program: the encounter, the recording, and the selection. The relationship between these three components are outlined in the diagram, or in language: an encounter has zero or more recordings, and a recording has zero or more selections.

```mermaid
erDiagram
    ENCOUNTER ||--o{ RECORDING : has
    RECORDING ||--o{ SELECTION : has
```

### Encounter

An encounter is defined as a short period of time in which a number of passive acoustic recordings are taken on a single species of marine animal. Subsequently, an encounter will contain the following data fields for definition:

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
