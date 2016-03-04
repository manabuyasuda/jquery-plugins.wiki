## インクルード
```html
<script src="dist/js/smooth-scroll.js"></script>
```

## デフォルト
```js
smoothScroll.init() ;
```

トップへ戻るボタンの場合は`#`だけ指定。デフォルトでは`data-scroll`属性を指定した要素に適応。

```html
<a href="#" data-scroll>トップに戻る</a>
```

ページ内リンクの場合は通常通り。

```html
<a href="#section1" data-scroll>○○へ移動</a>

<h2 id="section1">○○</h2>
```

## オプション指定
```js
smoothScroll.init({
  selector: '[data-scroll]', // スムーススクロールが有効なリンクに付ける属性
  selectorHeader: '[data-scroll-header]', // 固定ナビに付ける属性
  speed: 500, // 到達するまでの総時間(ミリ秒)
  easing: 'easeInOutCubic', // イージングの種類
  offset: 0, // 到達場所からズラすピクセル数
  updateURL: true, // 実行後のURLの末尾に#をつけるか
  callback: function () {} // コールバック関数 (到達時に実行される関数)
}) ;
```

イージングの種類は<a href="http://easings.net/ja">Easing Function 早見表</a>で確認できる。