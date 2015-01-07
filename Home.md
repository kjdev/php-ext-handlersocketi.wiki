Welcome to the php-ext-handlersocketi wiki!

## Connect
```php
    $hs = new HandlerSocketi('127.0.0.1', 9998);
    $fields = ['id', 'username', 'age'];
    $query = $hs->open_index('dbname', 'users', $fields);
```
## Get by primary key
```php
    $result = $query->find(5);
    var_dump($result);
```
## Get by index
```php
    $options = ['index' => 'username'];
    $query = $hs->open_index('dbname', 'users', $fields, $options);
    $result = $query->find('ryan', ['limit' => 1, 'offset' => 0]);
    var_dump($result);
```

## Multiple operations
```php
    $options = ['index' => 'username'];
    $query = $hs->open_index('dbname', 'users', $fields, $options);
    $result = $query->multi([
        ['find', 'ryan'],
        ['find', 'jane'],
    ]);
    var_dump($result);
```