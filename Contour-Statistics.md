# Creating Export

Contour Statistics are automatically calculated when Contour Files are uploaded to a recording in OCEAN. In the Recording Summary page, click on **Download Contour Stats** to save a comma separated values file to your local file system. This file will include contour stats for ONLY selections which have been validated. 

# Calculation Details

All of the following calculations are used to generate the Contour Statistics report. Where possible, calculations have been described in a single row in the table, however more complex logic has been described too.

All Contour Statistic calculations were made using a single contour CSV file where each Row contains a `Time`, `Peak Frequency`, and `Duty Cycle` (each of which are mentioned at various points throughout the calculation descriptions below. 


|Variable|Description|Logic|
|---|---|---|
|`FREQMAX`|Maximum frequency|The highest `Peak Frequency` value|
|`FREQMIN`|Minimum frequency|The lowest `Peak Frequency` value|
|`DURATION`|Contour duration|The last minus the first `Time` value, and dividing the result by 1000|
|`FREQBEG`|Begin frequency|The first `Peak Frequency` value|
|`FREQEND`|End frequency|The last `Peak Frequency` value|
|`FREQRANGE`|Frequency range|The last minus the first `Peak Frequency` values|
|`DCMEAN`|Duty cycle mean|The mean of all `Duty Cycle` values|
|`DCSTDDEV`|Duty cycle standard deviation|The standard deviation of all `Duty Cycle` values|
|`FREQMEAN`|Frequency mean|The mean of all `Peak Frequency` values|
|`FREQSTDDEV`|Frequency standard deviation|The standard deviation of all `Peak Frequency` values|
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
|`FREQCOFM`|Coefficient of frequency modulation|The sum of the absolute differences between consecutive `Peak Frequency` values excluding the first three elements, and dividing the result by 10000|
|`FREQSTEPUP`|Number of frequency step-ups|The number of times `Peak Frequency` increases (does not count two increases next to each other)|
|`FREQSTEPDOWN`|Number of frequency step-downs|The number of times `Peak Frequency` decreases (does not count two decreases next to each other)|
|`FREQNUMSTEPS`|Number of frequency steps|The `FREQSTEPUP` plus the `FREQSTEPDOWN`|
|`FREQSLOPEMEAN`|The mean of the frequency slope|The sum of all `Peak Frequency` differences (both increase and decrease) divided by the total number of `Peak Frequency` values|
|`FREQABSSLOPEMEAN`|The mean of the absolute frequency slope|The sum of all `Peak Frequency` differences (both increase and decrease as absolute positives) divided by the total number of `Peak Frequency` values|
|`FREQPOSSLOPEMEAN`|The mean of the positive frequency slope|The sum of all positive `Peak Frequency` step differences divided by the total number of positive `Peak Frequency` changes (or zero if no upward slope)|
|`FREQNEGSLOPEMEAN`|The mean of the negative frequency slope|The sum of all negative `Peak Frequency` step differences divided by the total number of negative `Peak Frequency` changes (or zero if no downward slope)|
|`FREQSLOPERATIO`|The frequency positive to negative slope ratio|The `FREQPOSSLOPEMEAN` divided by the `FREQNEGSLOPEMEAN` (or zero if no `FREQNEGSLOPEMEAN`)|


For the following calculations the concept of a `Slope` is based on three values: 0 (DOWN), 1 (FLAT), and 2 (UP), where DOWN, FLAT, and UP are assigned depending on the direction of `Peak Frequency` from one Row to the next. Each row except for the first has a `Slope`.
|Variable|Description|Logic|
|---|---|---|
|`FREQBEGSWEEP`|Frequency begin sweep|The average of the first three existing `Slope` values|
|`FREQBEGUP`|Frequency begin up|True/False whether `FREQBEGSWEEP` is UP|
|`FREQBEGDWN`|Frequency begin down|True/False whether `FREQBEGSWEEP` is DOWN|
|`FREQENDSWEEP`|Frequency end sweep|The average of the last three slope values|
|`FREQENDUP`|Frequency end up|True/False whether `FREQENDSWEEP` is UP|
|`FREQENDDWN`|Frequency end down|True/False whether `FREQENDSWEEP` is DOWN|

For the following calculations, a `Sweep` is calculated for all Rows except for the first and last. A `Sweep` can take the values of 0 (DOWN), 1 (FLAT), or 2 (UP). The calculation considers the `Slope` from the previous Row's `Peak Frequency` to the current Row's `Peak Frequency`, as well as the `Slope` from the current Row's `Peak Frequency` to the next Row's `Peak Frequency`. `Slope` combinations of UP-FLAT, FLAT-UP, and UP-UP, result in a `Sweep` of UP. `Slope` combinations of DOWN-FLAT, FLAT-DOWN, and DOWN-DOWN, result in a `Sweep` of DOWN. The `Slope` combination FLAT-FLAT results in a `Sweep` of FLAT. The `Slope` combination of UP-DOWN or DOWN-UP result in a `Sweep` of the previous `Sweep value.

**Note:** an issue with the legacy Java code meant that the very last Row has a `Sweep` of DOWN (realistically it should be left without a value as there is no next Row to calculate the `Slope` for).

|Variable|Description|Logic|
|---|---|---|
|`NUMSWEEPSUPDWN`|Number of UP-DOWN sweeps|The number of consecutive UP-DOWN `Sweep` pairs there are|
|`NUMSWEEPSDWNUP`|Number of DOWN-UP sweeps|The number of consecutive DOWN-UP `Sweep` pairs there are|
|`NUMSWEEPSUPFLAT`|Number of UP-FLAT sweeps|The number of consecutive UP-FLAT `Sweep` pairs there are|
|`NUMSWEEPSDWNFLAT`|Number of DOWN-FLAT sweeps|The number of consecutive DOWN-FLAT `Sweep` pairs there are|
|`NUMSWEEPSFLATUP`|Number of FLAT-UP sweeps|The number of consecutive FLAT-UP `Sweep` pairs there are|
|`NUMSWEEPSFLATDWN`|Number of FLAT-DOWN sweeps|The number of consecutive FLAT-DOWN `Sweep` pairs there are|
|`FREQSWEEPUPPERCENT`||Too complex to explain in a single row|
|`FREQSWEEPDWNPERCENT`||Too complex to explain in a single row|
|`FREQSWEEPFLATPERCENT`||Too complex to explain in a single row|

For the following calculations the concept of an inflection deviates from that which is mathematically correct. To maintain legacy this idea was maintained in OCEAN. An inflection occurs whenever an upward or downward trend in the `Sweep` values are broken (i.e. UP switches to DOWN or DOWN switches to UP). A FLAT `Sweep` maintaines the previous trend. For example, UP-FLAT-FLAT-FLAT-UP-UP-UP-FLAT-FLAT-DOWN would have an inflection at the tenth data point.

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

