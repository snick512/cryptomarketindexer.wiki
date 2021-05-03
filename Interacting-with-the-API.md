At this time CMI has a basic API to retrieve the price of a coin. There are few restrictions to using this - or you may also use your local instance.

`https://cmi.urcpu.com/api/?a=price&coin=dogecash`. JSON output (_json_pp_ to make it pretty): 

```json
$ curl "https://cmi.urcpu.com/api/?a=price&coin=dogecash" | json_pp
[...]
{
   "exchange" : "StakeCube",
   "id" : "49829",
   "coin_pair" : "DOGEC/BTC",
   "24h_volume" : "2422.83",
   "at_time" : "2021-05-02 15:51:53",
   "name" : "dogecash",
   "price_usd" : "0.130567"
}
```
Here are four quick ways to access the API using short, simple snippets. If you'd like to contribute extra languages, please do so!

## In PHP

```php
$json = file_get_contents('https://cmi.urcpu.com/api/?a=price&coin=dogecash');

$data = json_decode($json, true);

echo $data["name"]. " " .$data["price_usd"]. " " .$data["coin_pair"]. " " .$data["at_time"]. " " .$data["exchange"];
```
## In .NET C#
_- hollow87_
```c#
using System;
using System.Net.Http;
using System.Threading.Tasks;
using Newtonsoft.Json;

namespace CMISample
{
    class Program
    {
        static async Task Main(string[] args)
        {
            HttpClient client = new HttpClient();

            string jsonString = await client.GetStringAsync("https://cmi.urcpu.com/api/?a=price&coin=dogecash");

            CMIDataItem data = JsonConvert.DeserializeObject<CMIDataItem>(jsonString);

            Console.WriteLine($"id: {data.Id}");
            Console.WriteLine($"name: {data.Name}");
            Console.WriteLine($"exchange: {data.Exchange}");
            Console.WriteLine($"coin_pair: {data.CoinPair}");
            Console.WriteLine($"price_usd: {data.PriceUSD}");
            Console.WriteLine($"24h_volume: {data.Volume24h}");
            Console.WriteLine($"at_time: {data.AtTime}");
        }

        class CMIDataItem
        {
            public long Id { get; set; }
            public string Name { get; set; }
            public string Exchange { get; set; }
            [JsonProperty(PropertyName = "coin_pair")]
            public string CoinPair { get; set; }
            [JsonProperty(PropertyName = "price_usd")]
            public decimal PriceUSD { get; set; }
            [JsonProperty(PropertyName = "24h_volume")]
            public double Volume24h { get; set; }
            [JsonProperty(PropertyName = "at_time")]
            public DateTimeOffset AtTime { get; set; }
        }
    }
}
```
## In PowerShell
_- hollow87_
```powershell
$response = Invoke-WebRequest -Uri 'https://cmi.urcpu.com/api/?a=price&coin=dogecash'
$cmi = $response | ConvertFrom-Json
```
Then may be used as: 
```powershell
$cmi.id
$cmi.name
$cmi.exchange
$cmi.coin_pair
$cmi.'24h_volume'
$cmi.at_time
```
## In Python
_- joe_land_
```python
import requests
data = requests.get("https://cmi.urcpu.com/api/?a=price&coin=dogecash")
print(data.json())
```
Used as:
```python
data.json()['name']
```


`/api/` is accessing a local database to display content as real-time as it can get, no caching is used yet. 

`price` is also all for now. More may be added later such as timeframe searching.