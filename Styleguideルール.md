# Styleguide

## gulp-kss
### Styleguideを自動生成

> Styleguide用コメントの書き方
``//``を使用し段落ごとに、``//``で一行あけて記述

``Styleguide 4.3.1``
``Styleguide 4.3.2``
のように数字を上げることで``数字の昇順``でドキュメントに吐き出される

```
// Button Skins   = タイトル
// 
// Buttons Skins Color   = ディスクリプション
// 
// （マークアップ）
// Markup: <button class="{$modifiers}">Button Element</button>
// <div class="{$modifiers}">div Button</div>
// <a class="{$modifiers}">Link Button</a>
//
// （マークアップ用に表示するクラス名）
// .button-primary    - This button is primary.
// .button-secondary  - This button is secondary.
// .button-accent     - This button is accent.
// .button-info       - This button is info.
// .button-success    - This button is success.
// .button-warning    - This button is warning.
// .button-danger     - This button is danger.
// .button-disable    - This button is disable.
// .button-link       - This button is link.
// 
// Styleguide 4.3

button
  display: inline-block
  padding: 7px 10px
  +border-radius(3px)
  outline: none
  border: none
  color: #FFF
  &:hover
    color: #FFF
  &-primary
    @extend .button
    background-color: $primary-color
    &:hover
      background-color: lighten($primary-color, 5%)
  &-secondary
    @extend .button
    background-color: $secondary-color
    &:hover
      background-color: lighten($secondary-color, 5%)
  &-accent
    @extend .button
    background-color: $accent-color
    &:hover
      background-color: lighten($accent-color, 5%)
  &-info
    @extend .button
    background-color: $info-color
    &:hover
      background-color: lighten($info-color, 5%)
  &-success
    @extend .button
    background-color: $success-color
    &:hover
      background-color: lighten($success-color, 5%)
  &-warning
    @extend .button
    background-color: $warning-color
    &:hover
      background-color: lighten($warning-color, 5%)
  &-danger
    @extend .button
    background-color: $danger-color
    &:hover
      background-color: lighten($danger-color, 5%)
```
