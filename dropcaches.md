This endpoint purges the in-memory data cached in OpenTSDB. This includes all UID to name and name to UID maps for metrics, tag names and tag values.
[http://opentsdb.net/docs/build/html/api_http/dropcaches.html](http://opentsdb.net/docs/build/html/api_http/dropcaches.html)

### C# Code
```C#
    var result = await apiClient.GetAsync<dynamic>("api/dropcaches");
    Console.WriteLine(result);
```
### Result 
`{
  "message": "Caches dropped",
  "status": "200"
}`