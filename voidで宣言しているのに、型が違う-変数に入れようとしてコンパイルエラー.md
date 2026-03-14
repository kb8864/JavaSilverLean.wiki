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


> [!TIP]
> 戻り値」の2つの扱い方
> ①String val = s.getValue();
> 現実の動き： 自販機のボタンを押して、出てきたジュース（戻り値）を、自分のカバン（変数 val）にしっかりしまった状態。
> 
> ②戻り値を受け取らない。s.getValue();
> 現実の動き： 自販機のボタンを押した。ガコン！とジュース（戻り値）は確実に出てきた。でも、そのまま取り出し口に放置して立ち去った状態