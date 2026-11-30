# 第10回　Webエンジニアリング演習　レポート
## 学籍番号
(4724122)
## URLとファイルの対応
(/でアクセスするとapp内にあるpage.tsxがRootLayout関数のchildrenという引数として渡され、page.tsxに記述されている内容が画面に表示される。/aboutでアクセスするとapp/about内にあるpage.tsxがRootLayout関数のchildrenという引数として渡され、app/about/page.tsxに記述されている内容が画面に表示される。また、/todosでアクセスするとapp/todos内にあるpage.tsxがRootLayout関数のchildrenという引数として渡され、app/todos/page.tsxに記述されている内容が画面に表示される。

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

## layoutとchildrenの役割
()
## 3ページの動作確認
()