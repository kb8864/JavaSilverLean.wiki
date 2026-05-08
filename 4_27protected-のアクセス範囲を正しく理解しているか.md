<html><head></head><body><p>理由は、<code inline="">Book</code> クラスの <code inline="">printInfo()</code> が <strong>protected</strong> だからです。</p><pre><code class="language-java">protected void printInfo() {
    System.out.println(isbn);
}
</code></pre><p><code inline="">protected</code> は、ざっくり言うと次の範囲から呼び出せます。</p>
呼び出す場所 | 呼び出せる？
-- | --
同じクラス内 | ○
同じパッケージ内 | ○
別パッケージのサブクラス内 | ○
別パッケージの普通のクラス | ×

<p>今回のパッケージ関係はこうです。</p><pre><code class="language-java">package java4_27;

public class Book {
    protected void printInfo() { }
}
</code></pre><pre><code class="language-java">package ex27;

public class StoryBook extends Book {
}
</code></pre><pre><code class="language-java">package ex27;

public class Main {
}
</code></pre><p><code inline="">Book</code> は <code inline="">java4_27</code> パッケージ、<code inline="">Main</code> は <code inline="">ex27</code> パッケージです。<br>つまり、<code inline="">Main</code> から見ると <code inline="">Book</code> は<strong>別パッケージのクラス</strong>です。</p><p>そして <code inline="">Main</code> は <code inline="">Book</code> のサブクラスではありません。</p><pre><code class="language-java">public class Main {
}
</code></pre><p>なので、<code inline="">Main</code> から直接</p><pre><code class="language-java">strory.printInfo();
</code></pre><p>とは呼べません。</p><h2>「StoryBookはBookを継承しているのに？」について</h2><p>ここが少しややこしいです。</p><p>確かに <code inline="">StoryBook</code> は <code inline="">Book</code> を継承しています。</p><pre><code class="language-java">public class StoryBook extends Book {
}
</code></pre><p>なので、<strong>StoryBookクラスの中からなら</strong> <code inline="">printInfo()</code> を呼べます。</p><p>例えばこれはOKです。</p><pre><code class="language-java">package ex27;

import java4_27.Book;

public class StoryBook extends Book {
    public void showInfo() {
        printInfo();
    }
}
</code></pre><p>そして <code inline="">Main</code> からは、<code inline="">StoryBook</code> に用意した <code inline="">public</code> メソッドを呼びます。</p><pre><code class="language-java">package ex27;

public class Main {
    public static void main(String[] args) {
        StoryBook story = new StoryBook();
        story.setIsbn("123456789");
        story.showInfo();
    }
}
</code></pre><p>この場合は、<code inline="">showInfo()</code> は <code inline="">public</code> なので <code inline="">Main</code> から呼べます。<br>その中で <code inline="">StoryBook</code> が継承元の <code inline="">protected printInfo()</code> を呼んでいます。</p><h2>なぜ <code inline="">setIsbn()</code> は呼べるのか</h2><p><code inline="">setIsbn()</code> は <code inline="">public</code> だからです。</p><pre><code class="language-java">public void setIsbn(String isbn) {
    this.isbn = isbn;
}
</code></pre><p><code inline="">public</code> は別パッケージからでも呼べます。</p><p>一方で、<code inline="">printInfo()</code> は <code inline="">protected</code> なので、別パッケージの <code inline="">Main</code> からは直接呼べません。</p><h2>まとめ</h2><p>今回のコンパイルエラーの理由は、</p><pre><code class="language-java">strory.printInfo();
</code></pre><p>を呼び出している <code inline="">Main</code> クラスが、</p><pre><code class="language-text">Bookと別パッケージにある
かつ
Bookのサブクラスではない
</code></pre><p>からです。</p><p><code inline="">protected</code> メソッドを別パッケージから使いたいなら、サブクラス <code inline="">StoryBook</code> の中で呼び出し、必要なら <code inline="">public</code> メソッドで外に公開します。</p></body></html>