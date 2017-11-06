# Introduction
The CFF is basically the highest frequency an eye can perceive the flickering in a flickering light and not seeing it continuously. You can get the example dataset from http://www.statsci.org/data/general/flicker.html compares the CFF's from the human eye colours brown, blue and green. The example dataset was recorded with 19 subjects.

# Hypothesis
Our hypothesis is that the mean CFF of the population of people with brown, blue and green eyes varies.

# Zhu Li, Do The Thing!
## Bootstrap Dataset
Simply call Bootstrapit using the file path, which is in our case "_flicker.xlsx_" and set the number of [resamples](https://github.com/statistics4all/bootstrapit/wiki/Resampling). Calling Boostrapit simply takes your data and [resamples](https://github.com/statistics4all/bootstrapit/wiki/Resampling) it in our case _10000_ times. Shortly explained, it is drawing randomly values from the dataset with replacement. We basically repeated our experiment with 19 people _10000_ times.

```python
analysis_1 = Bootstrapit( 'flicker.xlsx', number_of_resamples = 10000 )
```
## Get Mean and Plot Barchart

```python
mean  = analysis_1.mean()
````
```python
analysis_1.barchart(mean, title = 'mean'  , xlabel = 'eye colour', ylabel = 'CFF (cycles/s)' )
````
## Export Results to Excel File (xlsx)
```python
analysis_1.export(mean, filename = "bootstrapit_results_mean.xlsx")
```

