# 第10回　Webエンジニアリング演習　レポート
## 学籍番号
(4724122)
## URLとファイルの対応
(Next.jsのApp Routerはapp内のフォルダ構成がURLのパスに対応しており、各フォルダ内のファイルが画面に表示される内容に対応している。/でアクセスするとapp内にあるpage.tsxがRootLayout関数のchildrenという引数として渡され、page.tsxに記述されている内容が画面に表示される。/aboutでアクセスするとapp/about内にあるpage.tsxがRootLayout関数のchildrenという引数として渡され、app/about/page.tsxに記述されている内容が画面に表示される。また、/todosでアクセスするとapp/todos内にあるpage.tsxがRootLayout関数のchildrenという引数として渡され、app/todos/page.tsxに記述されている内容が画面に表示される。

layout.tsxコード　→
import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link>
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}

確認結果　→
/を開くとトップページが開かれ、/aboutで開くとabout/page.tsxの内容が表示された。また/todosで開くとtodos/page.tsxの内容が表示された。
)
## layoutとchildrenの役割
(Layoutは各ページに共通する外枠のレイアウトを作るファイルである。app/layout.tsxはapp全体を包むルートレイアウトであり、Appフォルダの中にあるすべてのページに共通して適用されるレイアウトを作るファイルである。
ChildrenはPropsの１つで「画面そのもの」を渡す。Childrenは各ページの中身を受け取るプロパティである。つまりPropsの一つで、「画面そのもの」を渡す役割を担っている。

Layoutコード　→
import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link>
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}
)
## 3ページの動作確認
(appの中にtodosというフォルダを作り、その中にpage.taxというファイルを作成した。page.tsxにはTODOというタイトルとその説明を記入し、appのlayout.tsxにtodosのLinkを追加した。

Layoutコード　→
import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link>
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}

app/page.tsxのコード　→
import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Web Engineering TODO</h1>
      <p>Next.jsでTODOアプリを少しずつ作る</p>
      <Link href="/todos">Todos</Link>
    </main>
  );
}

app/todos/page.tsxのコード　→
export default function TodoPage() {
    return (
        <main>
            <h1>TODO</h1>
            <p>今後このページに一覧を作る</p>
        </main>
    );
}

確認結果　→
/todosで開くと「TODO」というタイトルと説明が表示された。またトップのリンクをクリックしても同様の内容が表示された。また3つのナビゲーションを行き来したが、外枠のレイアウトは変わらず、タイトルや説明内容が変わった。
)