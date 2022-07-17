Loading data that is made available by Socrata requires an application token in order to not be subject to [strict throttling limits](http://dev.socrata.com/docs/app-tokens.html). Without an app token, you will see the following warning message:

```
> import openpolicedata as opd
> src = opd.Source("Virginia")
> src.datasets["DataType"]  # An app token is needed if the requested DataType is Socrata
0    Socrata
Name: DataType, dtype: object
> t = src.load_from_url(2020, agency="Henrico Police Department")
WARNING:root:Requests made without an app_token will be subject to strict throttling limits.
```

To remove this warning and prevent throttling, complete the following steps:
1. Obtain an app token from Socrata: https://support.socrata.com/hc/en-us/articles/210138558-Generating-an-App-Token
2. Copy the App Token
3. Create an environment variable called SODAPY_API_KEY whose value is the App Token. ([Instruction for Linux](https://phoenixnap.com/kb/linux-set-environment-variable),  [Instructions for Windows](https://www.wikihow.com/Create-an-Environment-Variable-in-Windows-10))

