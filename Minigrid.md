## インクルード
```html
<script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/minigrid/2.0.0/minigrid.min.js"></script>
```

## デフォルト
```js
(function(){
  function grid() {
    minigrid({
      container: '.grid', // タイルUIの親要素を指定
      item: '.grid__item', // 子要素を指定
      gutter: 0 // 子要素の間のガターを指定
    });
  }
  // リサイズにも同じ処理をする
  window.addEventListener('resize', function(){
    grid();
  });
  grid();
})();
```

CSSは`float`などの指定は必要ない。オプションの`gutter`がよくわからなかったのと、CSSで管理したほうがいいと思うので`width`はCSSで指定する。

```css
.grid {
  width: 100%;
  margin: 0 auto;
}

.grid__item {
  width: 100%;
  padding: 1em;
}

@media (min-width: 300px) {
  .item {
    width: 50%;
  }
}

@media (min-width: 600px) {
  .item {
    width:33.3333%;
  }
}
```

style属性で`position`、`transform`、`width`、`height`が追加される。

CSSでアニメーションを追加する場合は`transform`プロパティを対象にする。`width`が指定されていると挙動が悪くなる。

```css
.grid__item {
  width: 100%;
  padding: 1em;
  transform: scale(0);
  transition: transform 0.3s cubic-bezier(0.785, 0.135, 0.150, 0.860); 
}

.grid__item--loaded {
  transform: scale(1);
}
```

`transition`プロパティは<a href="https://matthewlein.com/ceaser/">Ceaser</a>を使うといろいろ試せる。