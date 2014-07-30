### PHP 5.4.30 and XDebug 2.2.5
[Download PHP 5.4.30 Windows x86 Thread Safe](https://drive.google.com/uc?id=0B2BLuRGP3E2qX0gydlVxNEFqUmc)

[Download XDebug 2.2.5 for Windows](https://drive.google.com/file/d/0B2BLuRGP3E2qZjRraDRBeVNQVXc/edit?usp=sharing)

### Checking PHP version
```
cmd> php -v
PHP 5.4.30 (cli) (built: Jun 25 2014 18:06:41)
Copyright (c) 1997-2014 The PHP Group
Zend Engine v2.4.0, Copyright (c) 1998-2014 Zend Technologies
    with Xdebug v2.2.5, Copyright (c) 2002-2014, by Derick Rethans
```


### Edit php.ini to register xdebug dll file
```
[XDebug]
zend_extension=C:/xampp/php/ext/php_xdebug-2.2.5-5.4-vc9.dll
;xdebug.profiler_append = 0
;xdebug.profiler_enable = 1
;xdebug.profiler_enable_trigger = 0
;xdebug.profiler_output_dir = "C:\xampp\tmp"
;xdebug.profiler_output_name = "cachegrind.out.%t-%s"
xdebug.remote_enable = 1
xdebug.remote_handler = "dbgp"
xdebug.remote_host = "127.0.0.1"
xdebug.remote_port=9000
xdebug.trace_output_dir = "D:\xdebug"
xdebug.auto_trace=Off
xdebug.show_mem_delta=On
xdebug.collect_return=On
xdebug.collect_params=2
xdebug.trace_format=0
```

### Composer installation
[Visit the link for Composer installation step-by-step](https://getcomposer.org/doc/00-intro.md)


**Installation - *nix#**
```
curl -sS https://getcomposer.org/installer | php

Globally
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer

Globally (on OSX via homebrew)
brew update
brew tap homebrew/homebrew-php
brew tap homebrew/dupes
brew tap homebrew/versions
brew install php55-intl
brew install homebrew/php/composer
```

**Installation - Windows**
```
Manual Installation#
Change to a directory on your PATH and run the install snippet to download composer.phar:
C:\Users\username>cd C:\bin
C:\bin>php -r "readfile('https://getcomposer.org/installer');" | php

Create a new composer.bat file alongside composer.phar:
C:\bin>echo @php "%~dp0composer.phar" %*>composer.bat

```

### Install composer dependency globally
See the package that you want to install via composer globally at [packagist](https://packagist.org/).

For example: [https://packagist.org/packages/phpunit/phpunit](https://packagist.org/packages/phpunit/phpunit)

_Recommend to use a fix version to better control software configurations._

```
composer global require phpunit/phpunit=4.1.4
composer global require phpunit/phpunit-mock-objects=2.1.5
composer global require phpmd/phpmd=2.0.0
composer global require phpunit/phpunit-selenium=1.3.3
composer global require phpunit/phpunit-story=1.0.2
composer global require phpunit/phpunit-skeleton-generator=2.0.1
composer global require phpunit/dbunit=1.3.1
composer global require phpunit/phpcov=2.0.1
```