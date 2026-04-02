
## ## Javaのルール： メソッドに渡されるのは常に「データのコピー」である。

## ## 今回のケース： 「住所（参照）というデータ」のコピーを渡した。

### ### 結論： コピー先の住所をいくら書き換えても、元の変数が持っている住所は変わらない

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

## ## ステップ2：update(hero) を呼び出した瞬間
Javaは「値渡し」なので、変数 hero の中身（A番地というデータ）をコピーして、update メソッドの引数 h に渡します。

このとき、メモ帳が2枚になります。

test メソッドのメモ帳 hero： 「A番地」

update メソッドのメモ帳 h： 「A番地」 （コピーされたもの）

## ## ステップ3：h = new Hero("魔王"); を実行
h = new Hero("魔王");
新しく「魔王」という実体が作られます（住所は B番地 とします）。

update メソッド内のメモ帳 h の内容を、「B番地」に書き換えます。

<html><head></head><body><h3 data-path-to-node="14" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">なぜ「勇者」のままなのか？（違いの結論）</h3><p data-path-to-node="15" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">ここが「値としての参照」と「変数の参照」の決定的な違いです。</p>
種類 | 動き | 結果
-- | -- | --
値としての参照を渡す (Java) | **住所の「コピー」**を渡す。 | メモ h を書き換えても、元のメモ hero は「A番地」のままなので、出力は「勇者」になる。

</body></html>


### ### もし「魔王」に変えたい場合はどうする？
もし update メソッドで中身を書き換えたいなら、**「メモ（住所）の書き換え」ではなく「その住所にある家の中身」**をいじる必要があります。

```

public void update(Hero h) {
    // 住所(h)を書き換えるのではなく、その住所(A番地)にある名前を直接変える
    h.name = "魔王"; 
}
これなら、test メソッドの hero も同じ「A番地」を見ているので、結果は 「魔王」 になります。

```


<details><summary>文</summary>



#### ■ 該当箇所のコード

```java

package java4_28;

public class Main {

	public static void main(String[] args) {
		// TODO 自動生成されたメソッド・スタブ
		Sample s = new Sample(10);
		modifly(s.num);
		System.out.println(s.num);⭐️答えは１０

	}
	private static void modifly(int num) {
		num += 2;
	}

}


package java4_28;

public class Sample {
	int num;
	public Sample(int num) {
		this.num = num;
	}
	

}

```

#### ■

</details>

---


> [!IMPORTANT]
> 「Sample オブジェクトを渡したのではなく、その中にある『10』という数字（基本データ型）だけをコピーして渡したから」 です。

##10になる理由

### ### インスタンスの作成: Sample s = new Sample(10); により、メモリ（家）の中に num = 10 というデータが作られます。

⭐️メソッド呼び出し: modifly(s.num); を実行します。ここで渡している s.num は int 型（基本データ型） です。

この瞬間、s.num の中身である 「10」という数値だけ がコピーされ、メソッド側の変数 num に渡されます。

メソッド内の処理: num += 2; が実行されます。

書き換わったのは、メソッドの中に新しく作られた コピー用の num（12になった） だけです。

元の s.num（家の中のデータ）には一度も触れていません。

### 出力: System.out.println(s.num); を実行すると、最初から変わっていない元の 10 が表示されます。


もし「12」にしたい場合はどう書くべき？
もし modify メソッドで値を書き換えたいなら、「10という数字」ではなく「Sampleという家（オブジェクト）」の住所 を渡さなければいけません。
```

// Main.java
public static void main(String[] args) {
    Sample s = new Sample(10);
    modify(s); // 数字ではなく、オブジェクト（住所）を渡す
    System.out.println(s.num); // 結果は 12 になる！
}

// 引数をオブジェクト型にする
private static void modify(Sample s) {
    s.num += 2; // 「.」を使って、家の中の家具（num）を直接書き換える
}

```


> 
> 
>