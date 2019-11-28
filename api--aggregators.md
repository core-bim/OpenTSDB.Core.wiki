### /api/aggregators
This endpoint simply lists the names of implemented aggregation functions used in timeseries queries.
[/api/aggregators](http://opentsdb.net/docs/build/html/api_http/aggregators.html)
---
#### C# Code
```C#
 var result = await apiClient.GetAsync<dynamic>("/api/aggregators");
 Console.WriteLine(result);
