# PHPUnit + Selenium Example

## Files

*`/var/www/html/index.php` - phpcode to test*

```html
<!doctype html>
<html>
<head>
<title>login</title>
</head>
<body>
<form action="">
   <input type="text" name="username" id="username">
   <input type="text" name="password" id="password">
</form>
</body>
</html>
```

*`/var/www/html/Testlogin.php` - phpunit test*

```php
<?php

class TestLogin extends PHPUnit_Extensions_Selenium2TestCase {
public function setUp(){
$this->setHost('10.2.0.10');
$this->setPort(4444);
$this->setBrowser('chrome');
$this->setBrowserUrl('http://patsandbox.dev.avatarnewyork.com');
}

public function testHasLoginForm(){
$this->url('index.php');

$username = $this->byName('username');
$password = $this->byName('password');

$this->assertEquals('',$username->value());
$this->assertEquals('',$password->value());
}
}
```

## Run Test (on kang)
phpunit -t php53 patsandbox TestLogin
