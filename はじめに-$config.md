## 各種設定は index.php で行えます。
```php
<?php

ini_set( 'display_errors', 0 );

$config = array(); // (or) $config = [];

//index.phpのあるフォルダ
$config['root'] = '/path/to';
//modelフォルダの位置
$config['model'] = $config['root']. '/model';
//viewフォルダの位置
$config['view'] = $config['root']. '/view';]
//templateフォルダの位置
$config['template'] = $config['view']. '/template';
//controllerフォルダの位置
$config['controller'] = $config['root']. '/controller';
//404ファイルの位置(ページが見つからない時に呼び出します)
$config['404_file'] = $config['root']. '/404.php';
//デフォルトページ(indexが指定された場合、indexコントローラを呼び出す際に、URLではindexという文字を省略できます)
$config['index'] = 'index';
//以下の場合、 ?query=hoge/hoge でアクセスされた場合、 hogeコントローラの hogeアクションを呼び出します
$config['get_param'] = 'query';

require_once 'oss_framework.php';

```

## 関連
 * [はじめに index.php について](はじめに-index.php-について)