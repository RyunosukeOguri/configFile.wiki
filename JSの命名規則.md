
### JSの設計
1. base( 初期化、ブラウザ対応などのjs）
`` html5.js``, ``modernizr.custom.94407.js``
2. components/ ( プラグイン　）
``angular-snap.js``
``angular.min.js``
``jquery-2.1.3.min.js``

## app/ (WebApp用 Angular.js)
```
├── app
│   ├── app.js (gulpにより結合されたjs)
│   ├── modules（javscript, jQueryなどを使うための記述）
│   └── src
│       ├── app.config.js(初期設定や変数、配列等)
│       ├── controllers(モジュールタイプ: コントローラー）
│       │   ├── alertController.js
│       │   ├── animateController.js
│       │   ├── jobsController.js
│       │   ├── jobsSearchController.js
│       │   ├── jobsShowController.js
│       │   ├── mainController.js
│       │   ├── mypageController.js
│       │   ├── paymentsBanksController.js
│       │   ├── paymentsRecordsController.js
│       │   ├── postalController.js
│       │   ├── reportsController.js
│       │   ├── schedulesController.js
│       │   └── sessionsController.js
│       ├── directives（モジュールタイプ: ディレクティブ）
│       └── services（モジュールタイプ: サービス）
│           └── schedulesService.js
```
### Angular.js

基本的にAngular.jsの記法に則る。

> ファイルの上部にコメントアウトを入れる
```
/**
 *  controllers/jobsController.js  <= 階層、ファイル名
 *  LOUNGE_CROWD4web               <= プロジェクト名
 *
 *  @author Ryunosuke Oguri on 2015/10/12 <= author情報,　作成日
 *  Copyright © 2015年 Axis-motion. All rights reserved.
 */
```

> コントローラー名, メソッド名, 変数名はキャメルケース
```
app.controller(‘hogeFindController', ['$scope', '$http', '$timeout', function($scope, $http, $timeout) {
  $scope.init = function(){
    //初期の実行
  }
}
```

> メソッド名
```
var getHoge = function() {
}
```

> 変数名
```
var hogeType = {1,2,3};
```