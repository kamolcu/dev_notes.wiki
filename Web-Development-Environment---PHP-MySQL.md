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