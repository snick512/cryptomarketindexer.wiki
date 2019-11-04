# setsim.php
The "simulator" by default is set to reflect a basic portfolio. `mdie/setsim.php` is responsible for updating the coinlist table for each active (crawl=1) coin.

For example: 
```php
try {
[...]
    $price_final = $price_output * 10;

    $mysqli_owned = DB::query("UPDATE coinlist SET owned=%i WHERE slug=%s", 1000, $c);
    $mysqli_cash = DB::query("UPDATE coinlist SET cash=%i WHERE slug=%s", "10000", $c);
  }
```

`$price_final` would be the last indexed price for a coin. For example $1. Thus, $1 x 10 (shares). However, in the first query for updating coinlist `owned` is set to 1,000 and cash is set to 10,000. If you want to adjust either, simply make your edit. What I sometimes do is start off with the $price_final as cash to match the total owned.

That change would be: 
```php
try {
[...]
    $price_final = $price_output * 1000;

    $mysqli_owned = DB::query("UPDATE coinlist SET owned=%i WHERE slug=%s", 1000, $c);
    $mysqli_cash = DB::query("UPDATE coinlist SET cash=%i WHERE slug=%s", $price_final, $c);
  }
```

This is a temporary and direct way of editing. A todo is to bring frontend control for this.