### /api/query
http://opentsdb.net/docs/build/html/api_http/index.html
#
### C# Code
```C#  
 OpenTsdbClient apiClient = new OpenTsdbClient();
 
            QueryRequest quest = new QueryRequest();
            quest.Start = ConvertDateTimeInt(DateTime.Now.AddDays(-30)).ToString();
            quest.End = ConvertDateTimeInt(DateTime.Now).ToString();
            var search = new Dictionary<string, string>()
            {
                { "host","YL-01-01"},
                {"dc","lga" }
            };
            quest.Queries = new SubQueryRequest[] {
              new SubQueryRequest()
              {
                    Metric = "bridge",
                    Rate = true,
                    Aggregator = "sum",
                    Tags = search
             }
            };
            var result = await apiClient.PostAsync<dynamic>("/api/query", quest);

            Console.WriteLine(result);
```
### Result
```
[
  {
    "metric": "bridge",
    "tags": {},
    "aggregateTags": [
      "host",
      "dc"
    ],
    "dps": {
      "1573796728": 3.11,
      "1573796729": 1.46,
      "1574325428": 0.1,
      "1574325645": -0.08,
      "1574325705": -0.01,
      "1574325765": 0.61,
      "1574325825": -0.52,
    }
  }
]
```