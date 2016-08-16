Payment项目于2016年06月发布1.x版本。

7月又发布了2.x版本，这个版本进行了很大的变动。

支持支付宝除当面付以外的所有支付功能，支持微信支付除刷卡支付的所有支付功能。

**环境要求**

Payment SDK | PHP版本
---|---
2.x | cURL extension, mbstring, 5.5 ~ 7.0
1.x | cURL extension, 5.3 ~ 5.6

**安装要求**

* 方式一

通过composer，这是推荐的方式，可以使用composer.json 声明依赖，或者运行下面的命令。SDK 包已经放到这里 riverslei/payment

```php
    composer require "riverslei/payment:~2.0"
```

放入composer.json文件中

```php
    "require": {
        "riverslei/payment": "~2.0"
    }
```

* 方式二
直接下载安装，SDK 没有依赖其他第三方库，但需要参照 composer的autoloader，增加一个自己的autoloader程序。代码中以提供一个默认autolaod.php  可直接使用.
