[/api/aggregators](http://opentsdb.net/docs/build/html/api_http/aggregators.html)  
This endpoint simply lists the names of implemented aggregation functions used in timeseries queries.  
### C# Code
```C#
 ApiUrlConfig.ChangeBaseUrl("http://192.168.1.22:4242/");
 OpenTsdbClientapiClient = new OpenTsdbClient();
 var result = await apiClient.GetAsync<dynamic>("/api/aggregators");
 Console.WriteLine(result);
```
### Result
```
[
  "mult",
  "p90",
  "zimsum",
  "mimmax",
  "sum",
  "p50",
  "none",
  "p95",
  "ep99r7",
  "pfsum",
  "p75",
  "p99",
  "ep99r3",
  "ep95r7",
  "min",
  "avg",
  "ep75r7",
  "dev",
  "ep95r3",
  "ep75r3",
  "ep50r7",
  "ep90r7",
  "mimmin",
  "p999",
  "ep50r3",
  "ep90r3",
  "ep999r7",
  "last",
  "max",
  "count",
  "diff",
  "median",
  "squareSum",
  "ep999r3",
  "first"
]
```