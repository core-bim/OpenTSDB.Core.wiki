This endpoint purges the in-memory data cached in OpenTSDB. This includes all UID to name and name to UID maps for metrics, tag names and tag values.
[http://opentsdb.net/docs/build/html/api_http/dropcaches.html](http://opentsdb.net/docs/build/html/api_http/dropcaches.html)

### C# Code
```C#
    ApiUrlConfig.ChangeBaseUrl("http://192.168.1.22:4242/");
    OpenTsdbClient apiClient = new OpenTsdbClient();
    var result = await apiClient.GetAsync<dynamic>("api/dropcaches");
    Console.WriteLine(result);
```
### Result 
``` JSON
{
 "message": "Caches dropped",
  "status": "200"
} 