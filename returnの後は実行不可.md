
<details><summary>コード</summary>

```java
package java4_15;

public class Sample {
	public void method(int num) {
		if(num < 0)return;
		System.out.println("A");
		return;
		System.out.println("B");
	}

}


```



</details>


> [!TIP]
> returnは値を戻すのではなく、呼び出し元に戻るという意味も持つ。
> returnの後ろは到達不可なのでコンパイルエラーとなる