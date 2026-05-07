[code](8334b547d6e3c3d4187b10f7eafcb4471f3eecee)

このコードがコンパイルエラーとなるのは、「setValue メソッドは『何も返さない（void）』と約束しているのに、無理やり String 型の箱（val）で受け取ろうとしているから


<details><summary>文</summary>

```java
package java4_11;

public class Sample {
	private String value;
	public void setValue(String value) {⭐️ここは「引数（メソッドに渡すもの）」であって、「戻り値（メソッドから返ってくるもの）」ではない
　　　　　　　⭐️戻り値 void: 「処理が終わっても、結果は何も返さないよ」という約束
		this.value = value;
	}
	
	public String getValue() {
		return this.value;
	}
}

package java4_11;

public class Main {

	public static void main(String[] args) {
		// TODO 自動生成されたメソッド・スタブ
		Sample s = new Sample();
		String val = s.setValue("hello");//⭐️ここでコンパイルエラー。val という String 専用の受け取り箱を用意して、setValue が終わるのを待っている状態。でもSampleクラスは戻り値の型がvoidだから値は何も入っていないで返ってくる
		s.getValue(){
			System.out.println(val);
		}
	}

}


```



</details>


コンパイルエラーが発生するのは、**Mainクラスの4行目**です。

```java
String val = s.setValue("hello");
```

理由は、`setValue()` メソッドの戻り値が `void` だからです。

`Sample` クラスでは、`setValue()` はこう定義されています。

```java
public void setValue(String value) {
    this.value = value;
}
```

`void` は「戻り値がない」という意味です。
つまり、`s.setValue("hello")` は値を返しません。

そのため、

```java
String val = s.setValue("hello");
```

のように、戻り値を `String` 型の変数 `val` に代入することはできません。

正しく書くなら、こうです。

```java
s.setValue("hello");
String val = s.getValue();
System.out.println(val);
```

この場合の流れは、

```java
s.setValue("hello");   // 値をセットする
String val = s.getValue(); // 値を取得する
System.out.println(val);   // hello と表示
```

となります。

ちなみに、5行目の

```java
s.getValue();
```

自体はコンパイルエラーではありません。
`getValue()` は `String` を返しますが、その戻り値を使わずに捨てているだけなので、文法上はOKです。
