

結論から言うと、**static初期化ブロックは「一度だけ実行される」だけであって、「その値が変更できなくなる」わけではありません。**

今回のコードでは、`num` はこう定義されています。

```java
static int num;
```

これは **staticフィールド**です。
`final` は付いていないので、あとから値を変更できます。

## 実行順

コードはこちらですね。

```java
public class Sample {
    static int num;
    
    static {
        num = 50;
    }

    {
        num = 10;
    }

    public Sample() {
        num = 100;
    }
}
```

そして、

```java
Sample s = new Sample();
System.out.println(Sample.num);
```

を実行しています。

このときの流れはこうです。

```text
1. Sampleクラスが初めて使われる
2. static初期化ブロックが実行される
   num = 50

3. new Sample() によりインスタンス生成が始まる
4. インスタンス初期化ブロックが実行される
   num = 10

5. コンストラクタが実行される
   num = 100

6. Sample.num を出力する
   100
```

なので、最終的に出力されるのは、

```text
100
```

です。

## static初期化ブロックの役割

static初期化ブロックは、

```java
static {
    num = 50;
}
```

この部分です。

これは、**クラスが読み込まれたときに1回だけ実行される初期化処理**です。

つまり、

```text
static初期化ブロック = 最初に一度だけ実行される初期設定
```

です。

「一度設定したら変更できない」という意味ではありません。

## 変更できなくしたいなら `final`

値をあとから変更できないようにしたい場合は、`final` を使います。

```java
public class Sample {
    static final int num;

    static {
        num = 50;
    }

    public Sample() {
        num = 100; // コンパイルエラー
    }
}
```

この場合、`num` は `static final` なので、一度値を入れたら変更できません。

つまり、

```java
static int num;
```

は変更可能。

```java
static final int num;
```

は変更不可。

という違いです。

## 今回のポイント

今回の `num` は `static` なので、**Sampleクラス全体で共有される変数**です。

```java
Sample.num
```

としてアクセスしているのもそのためです。

ただし、共有されるだけで、変更禁止ではありません。

```java
static int num;
```

は、クラスに1つだけ存在する共有変数です。

その共有変数 `num` に対して、

```java
static {
    num = 50;
}
```

で `50` を入れ、

```java
{
    num = 10;
}
```

で `10` に上書きし、

```java
public Sample() {
    num = 100;
}
```

で `100` に上書きしています。

最後に入った値が `100` なので、

```java
System.out.println(Sample.num);
```

の出力は `100` になります。

## まとめ

あなたの考えのうち、

> static初期化子は最初に実行される

これは合っています。

ただし、

> static初期化子で入れた値は変更できない

ここが違います。

正しくは、

> static初期化子はクラス読み込み時に1回だけ実行される。
> ただし、`static` フィールド自体は `final` が付いていなければあとから変更できる。

です。
