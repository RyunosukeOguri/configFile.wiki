## SMACCS設計(SMACCSの概念を使用しています)

- Base/ normalize.css (初期化)
- Layouts/ (レイアウト系のスタイル) 例：l-header
- Components/（パーツで使えるスタイル） 例：.button-primary, collection-items
- Modules/ (js関連のモジュール) 例：.dropdown,.tab
- Themes/ (そのプロジェクトの固有のテーマカラーなどが主、Prefixに “ theme “ をつける） 例：.theme-color-primary

## BEM記法で統一する

### BEMとは？
- Block（塊, root）
- Element（要素）
- Modifier（状態や変化）

``.Block__Element--modifire``

○ ``.Block--modifire__Element``

○ ``.nav-list__items``

○ ``.theme-color-primary``

○ ``.Block__Element--is-active``

× ``.Block__Element-Element__Element``

× ``.Block__Element__Element``

× ``.Block__Element--modifire__Element``

## BEMの書き方

- BlockとElementの区切りはアンスコ2個（``__``）
- BlockまたはElementとModifierの区切りはハイフン2個（``--``）
- ModifierのKeyとValueの区切りはアンスコ1個(``_``)
- BlockやElementを2つ以上の単語で表す時はハイフン1個(``-``)