# ローカル環境設定

## 1. Git Clone
```
$ git clone git@github.com:fookyz/LOUNGE_CROWD4Web.git
$ git submodule
```

## 2. FuelPHP導入
```
$ php composer.phar update
$ php oil r install
```

## 3. DB設定
```
$ cp fuel/app/config/development/db.php.sample
$ vim fuel/app/config/development/db.php
```

## 4. AWS設定
```
$ cp fuel/app/config/development/aws.yml.sample
$ vim fuel/app/config/development/aws.yml
```

## 5. Migrate
```
$ php oil r migrate
     or
$ php oil r migrate:current
```

## 6. pngが黒背景になるバグを治す（phpdriverの不具合っぽく、背景透明のpngが黒くなる）
```
$ mv reference/image/driver.php fuel/core/classes/driver.php
```