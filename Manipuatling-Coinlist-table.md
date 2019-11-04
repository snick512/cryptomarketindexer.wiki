# coinlist table manipulation
By default, the "graphical" portion of CMI enables you to poll desired coins. If you want to manipulate them on a larger scale the following should help. But, this is mostly for coins that are _not_ in the coinlist table.

# Backup first!
`sudo mysqldump -u market -p market coinlist > coinlist_backup.sql`


## Adding coins
We should be logged into MySQL console: `sudo mysql -u root -A`
```sql
use market;
```
Once in, a simple query you can execute is seeing which coins are first enabled: 
```sql
select name,slug from coinlist where crawl="1";
```
Which should return: 
```sql
+----------------+----------------+
| name           | slug           |
+----------------+----------------+
| 1X2 Coin       | 1x2-coin       |
| BEAM           | beam           |
| Binance Coin   | binancecoin    |
| Bitcoin        | bitcoin        |
| Bitcoin Silver | bitcoin-silver |
| Bytecoin       | bytecoin       |
| Dogecoin       | dogecoin       |
| FXCoin         | fxcoin         |
| Litecoin       | litecoin       |
| Monero         | monero         |
| Sexcoin        | sexcoin        |
| Tezos          | tezos          |
| DogeCash       | dogecash       |
+----------------+----------------+
13 rows in set (0.00 sec)
```
Or something similar. 

So if you would want to add a coin, the direct query would be: 
```sql
insert into coinlist (name, slug, exchange, crawl) VALUES ("Some Thing", "some-thing", "the_exchange", "1");
```
The rest of the fields are able to be NULL, so they're mostly irrelevant at this time. `setsim.php` is responsible for handling the rest. Keep in mind, the exchange must already be in `exchanges.sql` for CMI to make sense of it when it attempts to display it on the website or index. 

If all is well:
```sql
mysql> select name,slug from coinlist where crawl="1";
+----------------+----------------+
| name           | slug           |
+----------------+----------------+
| 1X2 Coin       | 1x2-coin       |
| BEAM           | beam           |
| Binance Coin   | binancecoin    |
| Bitcoin        | bitcoin        |
| Bitcoin Silver | bitcoin-silver |
| Bytecoin       | bytecoin       |
| Dogecoin       | dogecoin       |
| FXCoin         | fxcoin         |
| Litecoin       | litecoin       |
| Monero         | monero         |
| Sexcoin        | sexcoin        |
| Tezos          | tezos          |
| DogeCash       | dogecash       |
| Some Thing     | some-thing     |
+----------------+----------------+
14 rows in set (0.00 sec)
```

## Deleting coins
Be very, very careful doing this. You should backup your coinlist table before making any changes.

```sql
delete from coinlist where slug="some-thing";
```

Hope this helps you!