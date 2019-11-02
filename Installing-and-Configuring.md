# Precursor
Since Cryptocurrency Market Indexer is in PHP it can be run many ways, but the easiest is by installing it in a general `/var/www/` or `/var/www/html` manner with de-facto apache2 or nginx. Only tested on apache2 and mongoose on Ubuntu 18.04. If anyone would like to contribute testing / install instructions for other platforms, please do so!

**Do not run this on a web facing machine**.

If upgrading go here: [Upgrading](https://github.com/snick512/cryptomarketindexer/wiki/Upgrading-from-0.1.6-to-0.2.7)

# Install / Configure

## 1. Let's download! 
```
git clone https://github.com/snick512/cryptomarketindexer.git
```
From this point, you can move the files over to /var/www/html by: 
```
cd /var/www/html
sudo cp -Ru /home/your-username/cryptomarketindexer/* .
sudo chown www-data:www-data -R *
```
Change the path accordingly. 

## 2. Download requirements
```
sudo apt install apache2
sudo apt install php php-curl libapache2-mod-php
sudo apt install mysql-server
```
## 3. Configuring MySQL 

After all is finished, I would recommend setting up MySQL to be a little secure. 
```
sudo mysql_secure_installation
```
Disallowing remote root login is advised. Once finished, let's login:
```
sudo mysql -u root -A
```` 
The following commands should setup a new database and user to go with it: 
```sql
create database market;
create user 'market'@'localhost' IDENTIFIED BY 'a-pass-here';
GRANT ALL PRIVILEGES on market.* to 'market'@'localhost';
```

## 4. Configuring PHP

CMI sets its on PHP configurations in some scripts via `ini_set()`, but it's recommended to make some adjustments in your apache's php.ini.

In `/etc/php/7.2/apache2/php.ini` or 7.1 (whichever version you installed), we want each to be as such:

```
display_errors = On
max_execution_time = 10000
max_input_time = 10000
max_input_vars = 10000
```
For the most part ini_set in each PHP script usually takes care of this, but if not it'll be in PHP's configuration, too. 

## 5. Configure MySQL in CMI

Three files need to be changed in CMI. 
```
mdie/meekdrodb.php
mdie/connect.php
search.php
```

Open opening each, you should see the following or similar: 
```php
$servername = "127.0.0.1";
$username = "";
$password = "";
$dbname = "";
```
In `meekdrodb.php`:
```php
  public static $dbName = '';
  public static $user = '';
  public static $password = '';
  public static $host = '127.0.0.1';
  public static $port = null;
  public static $encoding = 'latin1';
```

Replace each field with the MySQL details created above. 

## 6. Running prep.php

Navigate your web browser to http://127.0.0.1/, it should automatically go to prep.php where it'll lead to importing the SQL data. 

Optionally you can skip the prep.php and manually import them via SQL command (delete the prep.php if you use the manual method):

```
sudo mysql -u market -p market < /var/www/html/sql/coinlist.sql
sudo mysql -u market -p market < /var/www/html/sql/exchanges.sql
```

## 7. Setup a cron
In a terminal run: 
```
crontab -e
```
Once in, input: 
```
*/1 * * * * curl "http://127.0.0.1/mdie/crawl.php"
```
This will tell CMI to index every minute. 

### That's it!

By default there are around 30 coins enabled. You can search coins you want and enable them at will. 

Please report issues in the tracker.