Welcome to the PDOExtended wiki!

```php
# Create connection 
$dns = new Dsn();
$dns->setDriver(PDOE::DRIVER_MySQL);
$dns->setHost('localhost');
$dns->setUsername('root');
$dns->setPassword('');
$dns->setDatabase('test');
```

```php
# Make connection 
$db = new PDOE($dns);
```

```php
# simple new opportunities
$db->exec()
$db->execFile()
$db->query()
$db->queryFile()
$db->prepare()
$db->poolPrepare()
$db->queryCount()
$db->queryTime()
$db->logOn()
$db->logOff()
$db->tableExists()
$db->getScheme()
```