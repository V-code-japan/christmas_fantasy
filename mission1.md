# プログラミングでアイテムやブロックをとりだそう！

```block
player.onChat("run", function () {
    mobs.give(
    mobs.target(LOCAL_PLAYER),
    GRASS,
    64
    )
    mobs.give(
    mobs.target(LOCAL_PLAYER),
    IRON_SHOVEL,
    1
    )
})
```


## ブロックやアイテムをとりだすプログラミング
``||mobs.モブ||``にある``||mobs.アイテムを与（あた）える||``をつかうと、**すきなブロックやアイテムをじぶんにわたす**ことができます。
💡マークをおしておてほんをかくにんし、プログラムをつくってみましょう！
```block
player.onChat("run", function () {
    mobs.give(
    mobs.target(LOCAL_PLAYER),
    GRASS,
    64
    )
    mobs.give(
    mobs.target(LOCAL_PLAYER),
    IRON_SHOVEL,
    1
    )
})
```

## プログラムのじっこうほうほう
プログラムは、**つくっただけではうごきません**。
**じっこうボタン（▶ボタン）**をおしてゲームのがめんにもどったら、**T**をおしてチャットがめんをひらき、**run**とにゅうりょくしましょう！
