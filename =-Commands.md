[docs](https://github.com/south-coast-science/docs/wiki) > 
[software repositories](https://github.com/south-coast-science/docs/wiki/Software-repositories) > 
[scs_analysis](https://github.com/south-coast-science/scs_analysis/wiki)
***


### Command groups
Command-line utilities within the scs_analysis package fall into the following categories:

#### _**Authentication**_
These utilities are used to establish the identity of a user or device.

* [cognito_devices](cognito_devices)
* [cognito_email](cognito_email)
* [cognito_user_credentials](cognito_user_credentials)
* [cognito_user_identity](cognito_user_identity)
* [cognito_users](cognito_users)

#### _**Security relationships**_
These utilities are used to establish the access rights for a user, or visibility of a device and its data topics.
* [organisation_devices](organisation_devices)
* [organisation_path_roots](organisation_path_roots)
* [organisation_user_paths](organisation_user_paths)
* [organisation_users](organisation_users)
* [organisations](organisations)

#### _**Messaging client configuration**_
These utilities are used to establish the identity and access rights of the hosts system on either Amazon Web Services
(AWS) data infrastructure.

* [access_key](access_key)
* [aws_client_auth](aws_client_auth)

#### _**Time**_
These utilities are used to report the date and time and manipulate time representation.

* [localised_datetime](localised_datetime)
* [sample_iso_8601](sample_iso_8601)
* [sample_localize](sample_localize)
* [sample_time_shift](sample_time_shift)
* [timer](timer)

#### _**Network data sources**_
These utilities are used to receive data from processes on either the local host or the local area network.

* [socket_receiver](socket_receiver)
* [uds_receiver](uds_receiver)

#### _**Alerts**_
These utilities are used to trigger automated emails in a range of conditions.

* [alert](alert)
* [alert_status](alert_status)

#### _**Subscribing to / publishing live data**_
These utilities are used to subscribe to data messaging topics on either Amazon Web Services (AWS) data infrastructure.

* [aws_mqtt_client](aws_mqtt_client)

#### _**Device control**_
These utilities are used to establish command / response sessions over device control messaging topics on either Amazon Web Services (AWS) 
data infrastructure.

* [device_controller](device_controller)

#### _**Retrieving historic data**_
These utilities are used to retrieve stored data from either Amazon Web Services (AWS) data infrastructure.

* [aws_byline](aws_byline)
* [aws_topic_history](aws_topic_history)
* [aws_topic_origin](aws_topic_origin)
* [aws_upload_interval](aws_upload_interval)

#### _**File-based data management**_
These utilities are used to collate, store and retrieve data in comma-separated value (CSV) format, and to translate between CSV and JSON formats.

* [csv_join](csv_join)
* [csv_reader](csv_reader)
* [csv_writer](csv_writer)

#### _**Manipulating nodes within JSON documents**_
These utilities are used to modify JSON documents by either wrapping documents in topic-identifying tags, or accessing
nodes within documents.

* [aws_topic_publisher](aws_topic_publisher)
* [node](node)

#### _**Filtering and aggregating data**_
These utilities are used to apply simple numerical methods to streams of JSON data documents.

* [csv_collation_summary](csv_collation_summary)
* [csv_collator](csv_collator)
* [csv_segmentor](csv_segmentor)
* [gas_response_summary](gas_response_summary)
* [sample_aggregate](sample_aggregate)
* [sample_average](sample_average)
* [sample_collator](sample_collator)
* [sample_concentration](sample_concentration)
* [sample_distance](sample_distance)
* [sample_duplicates](sample_duplicates)
* [sample_error](sample_error)
* [sample_interval](sample_interval)
* [sample_low_pass](sample_low_pass)
* [sample_max](sample_max)
* [sample_median](sample_median)
* [sample_mdape](sample_mdape)
* [sample_midpoint](sample_midpoint)
* [sample_min](sample_min)
* [sample_noise](sample_noise)
* [sample_nullify](sample_nullify)
* [sample_range](sample_range)
* [sample_regression](sample_regression)
* [sample_slope](sample_slope)
* [sample_sort](sample_sort)
* [sample_stats](sample_stats)
* [sample_subset](sample_subset)

#### _**Charting**_
These utilities are used to generate Matplotlib charts from streams of JSON data documents.

* [histo_chart](histo_chart)
* [multi_chart](multi_chart)
* [single_chart](single_chart)

#### _**Estate management**_
These utilities are used to find the system configuration of remote devices.

* [baseline](baseline)
* [baseline_conf](baseline_conf)
* [client_traffic](client_traffic)
* [configuration_csv](configuration_csv)
* [configuration_monitor](configuration_monitor)
* [configuration_monitor_check](configuration_monitor_check)
* [configuration_report](configuration_report)
* [device_monitor](device_monitor)
* [device_monitor_status](device_monitor_status)
