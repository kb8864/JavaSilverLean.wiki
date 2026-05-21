
<img width="736" height="763" alt="スクリーンショット 2026-05-21 16 17 13" src="https://github.com/user-attachments/assets/69b09889-4bd3-499d-b08b-6b5a42826a96" />


<img width="672" height="520" alt="スクリーンショット 2026-05-21 16 17 57" src="https://github.com/user-attachments/assets/b7b79172-2fd9-4678-b4f8-65662fb4ba3c" />



`a.create();` がコンパイルエラーになる理由は、変数 `a` の型が **`Worker` 型** だからです。

```java
Worker a = new Engineer();
a.create();
```

このとき、右側の実体は `new Engineer()` です。
しかし、**コンパイル時に見られるのは左側の型、つまり `Worker` 型** です。

そして `Worker` インターフェースには、`work()` しか定義されていません。

```java
public interface Worker {
    void work();
}
```

つまり、`Worker` 型の変数 `a` から呼べるのは、基本的に `Worker` に定義されているメソッドです。

なので、

```java
a.work();   // OK
a.create(); // NG
```

になります。

---

## 今回のクラス関係

`Employee` は `Worker` を実装しています。

```java
public class Employee implements Worker {
    public void work() {
        System.out.println("work");
    }
}
```

そして `Engineer` は `Employee` を継承しています。

```java
public class Engineer extends Employee {
    public void create() {
        System.out.println("create future");
    }
}
```

なので、実体としての `Engineer` は、

```text
work()
report()
create()
```

を使える能力を持っています。

しかし、ここが重要です。

```java
Worker a = new Engineer();
```

このように `Worker` 型の変数に入れると、コンパイラは `a` を **Workerとして見る** ので、`Worker` に書かれていない `create()` は呼べません。Mainでは実際に `a.create();` と書いているため、ここでコンパイルエラーになります。

---

## イメージ

実体は `Engineer` です。

```java
new Engineer()
```

だから本当は `create()` を持っています。

でも、変数の型が `Worker` です。

```java
Worker a
```

なので、コンパイラはこう判断します。

```text
a は Worker 型である
↓
Worker に create() はあるか？
↓
ない
↓
コンパイルエラー
```

---

## b と c はなぜOKか

```java
Employee b = new Engineer();
b.work();
```

`b` は `Employee` 型です。
`Employee` には `work()` があるのでOKです。

```java
Engineer c = new Engineer();
c.report();
```

`c` は `Engineer` 型です。
`Engineer` は `Employee` を継承しているので、`Employee` の `report()` を使えます。 

---

## Java Silver 的な覚え方

```text
変数.メソッド()
```

と書いたとき、**そのメソッドを呼べるかどうかは、まず変数の型で判定される** と覚えてください。

今回なら、

```java
Worker a = new Engineer();
a.create();
```

は、

```text
Worker型に create() はない
```

のでコンパイルエラーです。

実体の `Engineer` に `create()` があっても、**Worker型として扱っている以上、そのままでは呼べません**。
