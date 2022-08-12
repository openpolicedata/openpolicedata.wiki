OpenPoliceData retrieves data from the websites of states, municipalities, and police departments from all around the United States. Sometimes, a few of these sites are down for maintenance or due to other issues. This is often a brief outage, but some sites are down for an extended period. When this occurs, if you try to access the data with OpenPoliceData, you will get an OPD_DataUnavailableError or another exception related to HTTP status errors.

One way to verify that the website is not working is to check the URL in a browser. The URL can be accessed by:
```
>> import openpolicedata as opd
>> # Assuming the Virginia Stops website is not working
>> source_name = "Virginia"
>> state = "Virginia"
>> table_type = "STOPS"
>> # Retrieve datasets. Multiple datasets may be return if data is separated into multiple
>> d = opd.datasets_query(source_name=source_name, state=state, table_type=table_type)
>> d.iloc[0]["URL"]  # Assuming that the desired datasets is the first one
'data.virginia.gov'
```
If the website cannot be accessed by an internet browser, OpenPoliceData also will not be able to access it.

Another way to check if a website is not working is to check our [outages](https://github.com/openpolicedata/opd-data/blob/main/outages.csv) spreadsheet. This is where we track the police data sites that we have observed not working and also when they become available again. The outages spreadsheet will tend to show sites that have been unavailable for longer periods of time.