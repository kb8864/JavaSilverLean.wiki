
Javaのルール： メソッドに渡されるのは常に「データのコピー」である。

今回のケース： 「住所（参照）というデータ」のコピーを渡した。

結論： コピー先の住所をいくら書き換えても、元の変数が持っている住所は変わらない

```
public void test() {
    Hero hero = new Hero("勇者"); // ①「住所を A番地
    update(hero);
    System.out.println(hero.name); // 結果は「勇者」のまま！
}

public void update(Hero h) {
    h = new Hero("魔王"); // ②住所を B番地
    // この時点で、呼び出し元の hero には一切影響がない
}
```


Javaの「値としての参照を渡す」の正体
Javaの変数（heroなど）の中には、オブジェクトそのものではなく、オブジェクトが置いてある**「メモリ上の住所（例：0x100）」**が入っています

test() メソッド内
Hero hero = new Hero("勇者");


メモリのどこかに「勇者」という実体が作られます（仮に住所を A番地 とします）。

変数 hero というメモ帳には、**「A番地」**と書き込まれます。

ステップ2：update(hero) を呼び出した瞬間
Javaは「値渡し」なので、変数 hero の中身（A番地というデータ）をコピーして、update メソッドの引数 h に渡します。

このとき、メモ帳が2枚になります。

test メソッドのメモ帳 hero： 「A番地」

update メソッドのメモ帳 h： 「A番地」 （コピーされたもの）

ステップ3：h = new Hero("魔王"); を実行
h = new Hero("魔王");
新しく「魔王」という実体が作られます（住所は B番地 とします）。

update メソッド内のメモ帳 h の内容を、「B番地」に書き換えます。

<html><head></head><body><h3 data-path-to-node="14" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">なぜ「勇者」のままなのか？（違いの結論）</h3><p data-path-to-node="15" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">ここが「値としての参照」と「変数の参照」の決定的な違いです。</p>
種類 | 動き | 結果
-- | -- | --
値としての参照を渡す (Java) | **住所の「コピー」**を渡す。 | メモ h を書き換えても、元のメモ hero は「A番地」のままなので、出力は「勇者」になる。

</body></html>


もし「魔王」に変えたい場合はどうする？
もし update メソッドで中身を書き換えたいなら、**「メモ（住所）の書き換え」ではなく「その住所にある家の中身」**をいじる必要があります。

```

public void update(Hero h) {
    // 住所(h)を書き換えるのではなく、その住所(A番地)にある名前を直接変える
    h.name = "魔王"; 
}
これなら、test メソッドの hero も同じ「A番地」を見ているので、結果は 「魔王」 になります。
```