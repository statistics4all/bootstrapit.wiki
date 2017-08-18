#Introduction
The CFF is basically the highest frequency an eye can perceive the flickering in a flickering light and not seeing it as continuous. You can get the example dataset from http://www.statsci.org/data/general/flicker.html compares the CFF's from the human eye colours brown, blue and green. The example dataset was recorded with 19 subjects.

# Hypothesis
Our hypothesis is that the mean CFF of the population of people with brown, blue and green eyes varies.

# Bootstrap Dataset
Simply call Bootstrapit using the file path, which is in our case "_flicker.xlsx_" and set the number of [resamples](https://github.com/statistics4all/bootstrapit/wiki/Resampling). 

```python
analysis_1 = Bootstrapit('flicker.xlsx', number_of_resamples = 10000 )
```
