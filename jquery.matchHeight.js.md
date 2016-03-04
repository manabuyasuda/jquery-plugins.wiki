## インクルード
```html
<script src="jquery.matchHeight.js" type="text/javascript"></script>
```

## デフォルト
class属性`item`を対象とする場合。

```js
$(function() {
    $('.item').matchHeight(options);
});
```

## オプション
オプションは指定しなくてもいい場合が多い。

```js
$(function() {
  $('.item').matchHeight({
    byRow: true, // 行を検出するか（true or false）
    property: 'height', // style属性として使用するプロパティ（'height' or 'min-height'）
    target: null, // （e.g. `$('.sidebar')`）
    remove: false // 
  });
});
```