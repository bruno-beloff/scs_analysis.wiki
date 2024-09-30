[docs](https://github.com/south-coast-science/docs/wiki) > 
[software repositories](https://github.com/south-coast-science/docs/wiki/Software-repositories) > 
[scs_analysis](https://github.com/south-coast-science/scs_analysis/wiki) > 
[commands](https://github.com/south-coast-science/scs_analysis/wiki/=-Commands) > 
[filtering and aggregating data](https://github.com/south-coast-science/scs_analysis/wiki/=-Commands#filtering-and-aggregating-data)
***


#### DESCRIPTION
The sample_interval utility is used to discover the jitter present in a data stream.

Input data must in the form of a JSON document. A command parameter specifies the path to the node within
the document that is to be measured. The node must represent time as an ISO 8601 localised datetime. The output of
the sample_interval utility includes the datetime value, and the time difference from the preceding value
in seconds.

#### SYNOPSIS
sample_interval.py [-p PRECISION] [-v] [PATH]

| Options |   |
|:--------|---|
| --version | show program's version number and exit | 
| -h, --help | show this help message and exit |
| -p PRECISION, --prec=PRECISION | precision (default 0 decimal places) |
| -v, --verbose | report narrative to stderr |

#### EXAMPLES
```
aws_topic_history.py -m1 /orgs/south-coast-science-demo/brighton/loc/1/gases | ./sample_interval.py -p3 rec
```

#### DOCUMENT EXAMPLE - INPUT
> {"tag": "scs-bgx-401", "rec": "2018-03-27T09:54:41.042+00:00", "val": {"NO2": {"weV": 0.29563, "aeV": 0.280879, "weC": 0.009569, "cnc": 61.0}, "Ox": {"weV": 0.406819, "aeV": 0.387443, "weC": -0.010706, "cnc": 34.7}, "NO": {"weV": 0.319692, "aeV": 0.292129, "weC": 0.028952, "cnc": 165.5}, "CO": {"weV": 0.395819, "aeV": 0.289317, "weC": 0.113108, "cnc": 311.3},
"sht": {"hmd": 82.4, "tmp": 12.6}}}

#### DOCUMENT EXAMPLE - OUTPUT
> {"time": "2018-03-27T10:14:51.028+00:00", "diff": 9.987}
