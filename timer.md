[docs](https://github.com/south-coast-science/docs/wiki) > 
[software repositories](https://github.com/south-coast-science/docs/wiki/Software-repositories) > 
[scs_analysis](https://github.com/south-coast-science/scs_analysis/wiki) > 
[commands](https://github.com/south-coast-science/scs_analysis/wiki/=-Commands) > 
[time](https://github.com/south-coast-science/scs_analysis/wiki/=-Commands#time)
***


#### DESCRIPTION
The timer utility is used to report elapsed time for a command line job. To use, it should be threaded into a pipeline, where it passes stdin to stout. 

On terminating, the timer utility reports a timedelta to stderr, in the form:

DAYS-HOURS:MINUTES:SECONDS.MILLISECONDS

#### SYNOPSIS
timer.py

#### EXAMPLES
```
csv_reader.py source*.csv | timer.py | csv_writer.py target.csv
```
