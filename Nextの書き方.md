# Next.js の書き方

このドキュメントでは、Next.js の書き方を簡単に解説します <br/>
(僕もよくわかっていない)

この[Zenn の記事](https://zenn.dev/y_ta/books/eec3b78567aeeb)(無料)がすんごいわかりやすい

下のやつ読まずにこっち読んだほうがいい気がする

## appRouter の仕組み

Next.js 13 以降では、app ディレクトリを使ったルーティング（App Router）が導入されました。これらを使うことで、簡単にルーティングができます。

### ディレクトリ構造がルートになる

app ディレクトリ内に作成した**フォルダ名がそのまま URL パスに対応**します。

```
app/
├─ page.tsx         // ルート (/)
├─ about/
│   └─ page.tsx     // /about
└─ products/
    └─ page.tsx     // /products
```

#### page.tsx がエントリーポイント

各ディレクトリの page.tsx ファイルが、そのパスに対応するページコンポーネントとして扱われます。

※絶対に page.tsx というファイル名じゃないといけない 詳しくは ↓ トグル

<details>

<summary>Next.jsで意味を持つファイル名</summary>

特殊ファイル名または規約ファイル (convention files) と呼ばれます。Next.js では、特定のファイル名が特別な役割を持つ設計がされています。

```
page.tsx: ページコンポーネント
layout.tsx: レイアウトコンポーネント
error.tsx: エラーハンドリング
loading.tsx: ローディング UI
not-found.tsx: 404 ページ
head.tsx: <head>タグのカスタマイズ
```

これらはファイルベースのルーティングと密接に関連しています。

</details>

#### レイアウトの再利用

layout.tsx ファイルを使って、複数のページ間で共通のレイアウトを簡単に設定できます。

```
app/
├─ layout.tsx       // 全ページ共通のレイアウト
├─ page.tsx         // / (ルート)
└─ about/
    ├─ layout.tsx   // /about以下専用のレイアウト
    └─ page.tsx     // /about
```

#### サーバーコンポーネント対応

デフォルトで React Server Components を採用しており、データフェッチなどを効率的に行えます。必要に応じて、"use client"を指定してクライアントコンポーネントを使用します。

```tsx
// サーバーコンポーネント（デフォルト）
export default function Page() {
  return <h1>これはサーバーコンポーネント</h1>;
}

// クライアントコンポーネント
("use client");
import { useState } from "react";

export default function Page() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>カウント: {count}</button>;
}
```

このように、App Router を使うことでコードの構造化が容易になり、効率的な開発が可能です。

## a タグじゃなくて Link タグを使おう

Next.js では Link タグを使うことにより、高速な画面遷移が可能になります。

```tsx
// aタグでリンクさせる(非推奨)
<a href="/test/hoge">aタグ</a> ❌️

// Linkタグでリンクさせる
import Link from "next/link";

<Link href="/test/hoge">linkタグ</Link> ✅️
```

## 画像は img タグじゃなくて Image タグを使おう

Next.js の Image コンポーネントは、画像の最適化を自動で行います。例えば、画面サイズに応じた画像のリサイズや遅延読み込みが簡単に実現できます。

```tsx
// imgタグで画像を表示する例（非推奨）
<img src="/example.png" alt="例" /> ❌️

// Imageタグを使う例
import Image from "next/image";

<Image src="/example.png" alt="例" width={500} height={300} /> ✅️
```

※width height を指定しないといけない たしか alt も必須やったはず

## スタティックファイルは public ディレクトリに置く

画像やアイコン、robots.txt などのスタティックファイルは public ディレクトリに配置し、直接 URL でアクセス可能です。<br/>

```
public/
├─ favicon.ico
├─ images/
│   └─ logo.png
```

```html
<image src="/images/logo.png" alt="logo" width="{500}" height="{300}" /> ✅️
```

## getStaticProps と getServerSideProps を使い分けよう

Next.js では、データフェッチの方法をページごとに選べます。

getStaticProps: ビルド時にデータ取得（静的生成）
getServerSideProps: リクエストごとにデータ取得（サーバーサイドレンダリング）

```tsx
// getStaticProps の例
export async function getStaticProps() {
  const data = await fetch("https://example.com/api").then((res) => res.json());
  return { props: { data } };
}

// getServerSideProps の例
export async function getServerSideProps() {
  const data = await fetch("https://example.com/api").then((res) => res.json());
  return { props: { data } };
}
```

## API ルートの仕組み

Next.js ではバックエンドの API を簡単に作成できます。pages/api ディレクトリにファイルを作成すると、自動的にエンドポイントになります。

```
pages/
├─ api/
│   └─ hello.ts       // /api/hello がエンドポイント
```

```ts
// /api/hello.ts の例
export default function handler(req, res) {
  res.status(200).json({ message: "Hello, Next.js!" });
}
```
