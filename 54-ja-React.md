<details>
<summary><big><big><strong>目次</strong></big></big>- 展開/折りたたみ</summary>

1. [reactプロジェクトの作成](#1-react-프로젝트-생성)
2. [リアクトの基礎](#2-리엑트의-기초)
   1. [フォルダ構造と説明](#21-폴더-구조와-설명)
      1. [個々のファイルの説明](#211-개별-파일-설명)
      2. [JavaScriptとTypeScriptファイルの違い](#212-javascript와-typescript-파일의-차이)
   2. [コンポーネント](#22-컴포넌트)
      1. [SPAでコンポーネントとして画面を作成する](#221-spa에서-컴포넌트로-화면-만들기)
      2. [コンポーネント名はなぜ大文字で始めるのですか？](#222-컴포넌트-이름은-왜-대문자로-시작할까)
      3. [コンポーネントはJSXでタグのように使用します](#223-컴포넌트는-jsx에서-태그처럼-사용한다)
      4. [エクスポートとインポート](#224-export와-import)
      5. [関数コンポーネントの戻り値](#225-함수-컴포넌트의-반환값)
      6. [関数コンポーネントとクラスコンポーネント](#226-함수-컴포넌트와-클래스-컴포넌트)
      7. [JSX文法と規則](#227-jsx-문법과-규칙)
         1. [JSX変換とReact.createElement](#2271-jsx-변환과-reactcreateelement)
         2. [JSXのエスケープ処理とHTML挿入注意](#2272-jsx의-이스케이프-처리와-html-삽입-주의)
         3. [JSXでコメントを作成する](#2273-jsx에서-주석-작성하기)
      8. [コンポーネントの分離と組み合わせ](#228-컴포넌트-분리와-조합)
   3. [条件、分岐、繰り返し処理](#23-조건-분기-반복처리)
      1. [条件付きレンダリング](#231-조건부-렌더링)
      2. [リストのレンダリング](#232-목록-렌더링)
         1. [リストレンダリングのキー](#2321-리스트-렌더링의-key)
3. [コンポーネント開発](#3-컴포넌트-개발)
   1. [リレンダリングタイミング](#31-리렌더링-타이밍)
   2. [props](#32-props)
      1. [propsのデータ型](#321-props의-데이터-유형)
      2. [props構造分解とデフォルト](#322-props-구조-분해와-기본값)
      3. [関数propsとイベント処理](#323-함수-props와-이벤트-처리)
      4. [children](#324-children)
   3. [state 基本 useState](#33-state-기본-usestate)
      1. [関数型更新](#331-함수형-업데이트)
      2. [State 不変性](#332-state-불변성)
4. [イベント処理](#4-이벤트-처리)
   1. [Reactイベントとハンドラ](#41-react-이벤트와-핸들러)
   2. [イベントの伝播](#42-이벤트-전파)
      1. [キャプチャとバブルステージ](#421-캡처와-버블-단계)
      2. [stopPropagationによる伝播の中断](#422-stoppropagation으로-전파-중단)
   3. [preventDefaultでデフォルトの動作をキャンセル](#43-preventdefault로-기본-동작-취소)
5. [発泡](#5-폼)
   1. [フォーム入力値の管理](#51-폼-입력값-관리)
      1. [targetとcurrentは何が違うのか？](#511-target과-current는-무엇이-다른가)
      2. [制御コンポーネント](#512-제어-컴포넌트)
      3. [非制御コンポーネント](#513-비제어-컴포넌트)
   2. [入力要素によるフォームの実装例](#52-입력-요소에-따른-폼-구현-예제)
      1. [入力要素をstateとして管理する](#521-입력-요소를-state로-관리하기)
      2. [ネストされたオブジェクトの状態の更新](#522-중첩-객체-state-업데이트)
      3. [配列ステートの更新](#523-배열-state-업데이트)
      4. [Immerでネストした状態を更新する](#524-immer로-중첩-state-업데이트)
   3. [React Hook Form](#53-react-hook-form)
      1. [インストール](#531-설치)
      2. [基本的な使い方](#532-기본-사용법)
6. [Hookの活用](#6-hook-활용)
   1. [useState: state と setter](#61-usestate-state와-세터)
   2. [useEffect: 外部システムと同期](#62-useeffect-외부-시스템과-동기화)
   3. [useRef: レンダリングと分離された値参照](#63-useref-렌더링과-분리된-값-참조)
   4. [useContext: 深いコンポーネントに値を渡す](#64-usecontext-깊은-컴포넌트에-값-전달)
   5. [useReducer: 複雑な状態の更新](#65-usereducer-복잡한-상태-갱신)
   6. [パフォーマンスの最適化 Hook](#66-성능-최적화-hook)
   7. [useId: アクセシビリティ ID の生成](#67-useid-접근성-id-생성)
   8. [優先順位のあるUIの更新](#68-우선순위가-있는-ui-업데이트)
   9. [アクション19のアクションフック](#69-react-19의-action-hook)
7. [組み込みコンポーネント](#7-임베디드-컴포넌트)
   1. [Fragment](#71-fragment)
   2. [StrictMode](#72-strictmode)
   3. [Profiler](#73-profiler)
   4. [Suspense](#74-suspense)
   5. [コンポーネント遅延のロード](#75-컴포넌트-지연-로드하기)
   6. [ネットワーク経由でデータをインポートする](#76-네트워크를-통해-데이터-가져오기)
   7. [ロード・エラー・空き結果処理](#77-로딩오류빈-결과-처리)
8. [コンポーネント開発におけるスタイル](#8-컴포넌트-개발에서의-스타일)
   1. [Styled JSX](#81-styled-jsx)
   2. [styled-components](#82-styled-components)
   3. [Emotion](#83-emotion)
9. [リアクトルーター](#9-리액트-라우터)
   1. [SPA](#91-spa)
   2. [ルーターなしでコンポーネントを配置する](#92-라우터-없이-컴포넌트-배치)
   3. [ルーターを使用して配置](#93-라우터를-사용해서-배치)
   4. [パスパラメータ](#94-경로-매개변수)
   5. [リンクにページを移動](#95-link로-페이지-이동)
   6. [NavLinkで現在位置を表示](#96-navlink로-현재-위치-표시)
10. [ポータル](#10-포털)
   1. [PortalでDOMの位置を分離する](#101-portal로-dom-위치-분리하기)
   2. [Error Boundaryでレンダリングエラーを処理する](#102-error-boundary로-렌더링-오류-처리)
11. [リエクトライブラリを活用する](#11-리엑트-라이브러리-활용하기)
   1. [MUI MaterialによるUIの設定](#111-mui-material로-ui-구성)
   2. [Storybookでのコンポーネント開発](#112-storybook에서-컴포넌트-개발)
   3. [TanStack Queryでサーバーの状態を管理する](#113-tanstack-query로-서버-상태-관리)
12. [テスト](#12-테스트)
   1. [テストの種類](#121-테스트의-종류)
   2. [テストツールの選択](#122-테스트-도구-선택)
   3. [実務でテストを選ぶ](#123-실무에서-테스트-고르기)

</details>

---

<a id="1-react-프로젝트-생성"></a>
<details>
<summary><big><big><strong>1. reactプロジェクトの作成</strong></big></big>- 展開/折りたたみ</summary>

CRA（Create React App）は、Reactプロジェクトを作成する過去の標準的な方法で、基本的なJavaScriptプロジェクトとTypeScriptテンプレートをサポートしています。プロジェクトの作成に必要なパッケージも一緒にインストールします。

このコースではViteとTypeScriptを使用します。 Viteは、高速で軽量な開発サーバーとビルドツールです。

|ステップ|命令と結果|
| --- | --- |
|1. プロジェクトの作成| `npm create vite@latest 프로젝트이름 -- --template react-ts` |
|2. プログラムのインストール| `npm install` |
|3. サーバーのオン（実行）| `npm run dev` |
|4. ビルド| `npm run build`実行時`dist/`フォルダができた（`npm run preview`で確認可能）|

</details>

<a id="2-리엑트의-기초"></a>
<details>
<summary><big><big><strong>2. リエクトの基礎</strong></big></big>- 展開/折りたたみ</summary>

Reactプロジェクトには、画面を作るライブラリと開発・ビルドを助けるツールが一緒にインストールされます。`package.json`でパッケージと実行コマンドを確認できます。

|区分|説明|はい|
| --- | --- | --- |
| `dependencies` |アプリの実行に必要なライブラリ| `react`, `react-dom` |
| `devDependencies` |開発、タイプ検査、ビルドに使用するツール| `vite`, `typescript`, `@vitejs/plugin-react` |
| `scripts` |頻繁に実行するコマンドを登録する項目| `npm run dev`, `npm run build` |

`npm install`銀`package.json`に宣言されたパッケージをインストールし、`package-lock.json`はインストールされているパッケージのバージョンを記録し、開発環境の違いを減らします。

<a id="21-폴더-구조와-설명"></a>
<details>
<summary><big><strong>2.1 フォルダ構造と説明</strong></big>- 展開/折りたたみ</summary>

ViteとReact、TypeScriptテンプレートで作成された基本的なプロジェクトには、次の構造があります。プロジェクトの設定やアドインによって、ファイルとフォルダは異なる場合があります。

```text
프로젝트/
├── public/              정적 파일 (빌드 과정에서 그대로 복사)
├── src/                 React 애플리케이션 소스
│   ├── assets/          컴포넌트에서 사용하는 이미지 등의 자원
│   ├── App.tsx          최상위 애플리케이션 컴포넌트
│   ├── main.tsx         애플리케이션 진입점
│   └── ...              기능별 컴포넌트와 스타일
├── index.html           브라우저가 처음 받아 보는 HTML
├── package.json         패키지와 npm 명령
├── package-lock.json    설치 패키지 버전 기록
├── tsconfig*.json       TypeScript 설정
└── vite.config.ts       Vite 설정
```

#### 2.1.1 個別ファイルの説明

##### 2.1.1.1 ようこそページ:`index.html`

Viteプロジェクトでは`index.html`この`public/`ではなく、プロジェクトのルートにあります。ブラウザが最初に表示するHTMLで、Reactが画面を配置するDOM要素とTypeScriptエントリファイルを指定します。一方、Create React App（CRA）の基本構造では、開始HTML`public/index.html`にありました。

```html
<div id="root"></div>
<script type="module" src="/src/main.tsx"></script>
```

`public/`にはアプリコードから`import`せずに、指定されたURLに直接提供する静的ファイルを残します。たとえば、ファビコン（`favicon.ico`）、検索エンジンクロールルールファイル（`robots.txt`）、PWAマニフェスト（`manifest.webmanifest`）、直接パスとして使用する画像などを置くことができます。

```text
public/
├── favicon.ico
├── robots.txt
└── images/
    └── logo.png
```

Viteは`public/`中のファイルをビルドした結果`dist/`にパスとファイル名を保持したままコピーします。したがって、`public/images/logo.png`アプリで`/images/logo.png`パスとして参照できます。

```tsx
<img src="/images/logo.png" alt="로고" />
```

コンポーネントから直接`import`使用する画像などは通常`src/assets/`に置きます。これらのファイルはViteのビルドプロセスで処理され、結果のファイル名やパスが異なる場合があります。まとめると`public/`はURLとファイル名をそのまま維持しなければならないファイルに、`src/assets/`は、ソースコードから取得して使用するリソースに適しています。

##### 2.1.1.2 `src/main.tsx`：アプリエントリポイントとレンダリング

`index.html`この呼び出し`main.tsx`はReactアプリの開始点です。このファイルは`#root`要素を見つけてReactルートを作成し、その中に最上位のコンポーネントである`<App />`をレンダリングします。

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

`createRoot`はReactが管理するDOM領域を設定し、`render`は、その領域に渡したReact要素を画面に表示します。`<StrictMode>`は開発中に潜在的な問題を見つけるのを助けるチェック機能であり、ユーザーに見える別のUIを作成しません。

##### 2.1.1.3 `src/App.tsx`：トップレベルコンポーネント

`App.tsx`は、アプリのメイン画面とサブコンポーネントを組み合わせたスタートアップコンポーネントです。 JSXを返します。`main.tsx`秋`<App />`をレンダリングすると、Reactは`App`とその下のコンポーネントを画面に反映します。

```tsx
function App() {
  return (
    <main>
      <h1>안녕하세요, React!</h1>
    </main>
  );
}

export default App;
```

レンダリングは、コンポーネントが返したJSXに基づいて画面を計算してDOMに反映するプロセスです。初めてアプリを起動したときだけでなく、`state`が変わるなど画面に影響する変化が生じた場合、Reactはコンポーネントを再実行して必要な部分を更新します。コンポーネント関数の再実行とブラウザDOM全体の新規作成は異なります。[リレンダリングが発生する時点は、第3章「コンポーネント開発」のリレンダリングタイミングを参照してください。](#31-리렌더링-타이밍).

実行フローをクリーンアップすると、次のようになります。

```text
index.html → src/main.tsx → src/App.tsx → 화면에 표시
```

#### 2.1.2 JavaScriptとTypeScriptファイルの違い

JavaScriptファイルは通常`.js`または`.jsx`、TypeScriptファイルは`.ts`または`.tsx`拡張子を使用します。 JSX文法を一緒に書くReactコンポーネントはそれぞれ`.jsx`, `.tsx`で書く。

- **TypeScript**：開発中の型を調べるため、誤ったデータ型を事前に確認できます。
- **JavaScript**: 別の型チェックがないため、データ型が合わない問題を実行中にしか検出できません。

TypeScriptの型表記は、ビルド中に削除され、JavaScriptに変換されます。最終的にブラウザはJavaScriptを実行します。

</details>

<a id="22-컴포넌트"></a>
<details>
<summary><big><strong>2.2 コンポーネントとは？</strong></big>- 展開/折りたたみ</summary>

コンポーネントは、画面を構成する再利用可能な単位です。ボタンやタイトルなど、小さなUIからページ全体までコンポーネントで作成でき、複数のコンポーネントを組み合わせて画面を構成します。

このコースでは、関数でコンポーネントを定義します**関数コンポーネント**を使用します。関数コンポーネントはJSXを返し、コンポーネント名は大文字で始まります。

#### 2.2.1 SPAでコンポーネントとして画面を作成する

Reactアプリは通常、シングルページアプリケーション、シングルページアプリケーション（SPA）方式で動作します。従来のマルチページWebサイトでは、別のページに移動すると、ブラウザがサーバーに新しいHTML文書を要求し、受信した文書で画面を再表示することがよくあります。 SPAは最初にHTML文書を読み込んだ後、画面が変わるたびに文書全体を再要求するのではなく、アプリ内で必要なコンポーネントをレンダリングまたは置き換えて画面を整理します。

たとえば、リスト画面から詳細画面に移動するときは、リストコンポーネントを下げて詳細コンポーネントをレンダリングしたり、2つのコンポーネントを組み合わせて一部の画面のみを変更したりできます。画面切り替えは、ルータが現在のアドレスに合ったコンポーネントを選択するように実装できます。ただし、SPAもサーバーにデータを要求でき、ブラウザの更新や外部ページに移動するときは新しい文書を要求できます。

```tsx
function Greeting() {
  return <h1>안녕하세요, React!</h1>;
}
```

#### 2.2.2 コンポーネント名はなぜ大文字で始まるのか？

JSXで小文字で始まるタグは、`<div>`, `<button>`同様にHTML要素として解釈されます。一方、大文字で始まるタグはJavaScriptで定義されたコンポーネントとして解釈されます。したがって、自分で作成したコンポーネントは大文字で始まる名前を使用する必要があります。

```tsx
function Greeting() {
  return <p>반갑습니다.</p>;
}

function App() {
  return (
    <main>
      <Greeting />
    </main>
  );
}
```

`<Greeting />`銀`Greeting`コンポーネントを画面に含めることを意味します。`<greeting />`同様に小文字で書くと、ReactコンポーネントではなくHTMLタグとして扱われます。

#### 2.2.3 コンポーネントは JSX でタグのように使用する

コンポーネントは通常の関数のように直接呼び出すよりも`<Greeting />`のようなJSXタグの形式で使用します。 JSXはこの表記をReactが解釈できる要素に変換し、Reactはその要素を画面にレンダリングします。

```tsx
function Greeting() {
  return <p>안녕하세요!</p>;
}

function App() {
  return (
    <section>
      <h1>인사말</h1>
      <Greeting />
      <Greeting />
    </section>
  );
}
```

同じコンポーネントを複数回配置することも、コンポーネントが返すJSX内に他のコンポーネントを組み合わせることもできます。`<Greeting />`同様に、スラッシュで閉じる表記は、内容のないコンポーネントに使用するJSX文法です。

コンポーネント`Greeting()`同様に直接呼び出すと、Reactがコンポーネントを管理するフローをスキップするので、JSXタグとして使用する必要があります。コンポーネントはReactにレンダリングする`<Greeting />`形で配置します。

#### 2.2.4 `export`と`import`

コンポーネントを他のファイルでも使用するには、そのファイルから`export`そして、使用するファイルから`import`します。同じファイル内でのみ書き込むコンポーネントであれば、必ずエクスポートする必要はありません。

```tsx
// Greeting.tsx
export default function Greeting() {
  return <p>안녕하세요!</p>;
}
```

```tsx
// App.tsx
import Greeting from './Greeting';

function App() {
  return <Greeting />;
}

export default App;
```

`export default`はファイルからデフォルトにエクスポートする値を指定し、`import Greeting from './Greeting'`はその値を取得します。`export`は、コンポーネントを他のファイルで使用できるようにするJavaScriptモジュール文法であり、コンポーネントになるための必須条件ではありません。

#### 2.2.5 関数コンポーネントの戻り値

コンポーネントは、画面に表示するJSXを返します。複数の要素を返すには、1 つの親要素でラップするか、`<>...</>`文法のフラグメントで囲みます。

```tsx
function Profile() {
  return (
    <>
      <h2>홍길동</h2>
      <p>React 학습 중</p>
    </>
  );
}
```

コンポーネントは条件に応じて何も表示しないとき`null`を返すこともできます。 JSXを返す関数だと理解すれば、始めるのに十分です。

#### 2.2.6 関数コンポーネントとクラスコンポーネント

Reactコンポーネントは関数またはクラスとして定義できます。過去には、クラスコンポーネントが状態とライフサイクル機能を担当していましたが、現在は関数コンポーネントとフックを使用する方法が一般的です。このコースでは、関数コンポーネントに基づいて説明します。

<details>
<summary><strong>2.2.7 JSX文法と規則</strong>- 展開/折りたたみ</summary>

JSX（JavaScript XML）は、JavaScriptコード内でHTMLに似た文法でUI構造を表現できるようにするJavaScript拡張文法です。 Reactを作っていたFacebook（現在Meta）で導入しており、JSX自体がブラウザが理解するHTMLやJavaScriptではない。 Viteなどのビルドツールは、JSXをブラウザが実行できるJavaScriptに変換します。

```tsx
const title = 'React';

function Welcome() {
  return <h1>안녕하세요, {title}!</h1>;
}
```

JSX内でJavaScript式を使用するには中括弧`{}`で包みます。変数や関数呼び出し、算術式などを入れることができますが、`if`ドア`for`ドアのようにステートメントを直接置くことはできません。条件によって異なる内容を表示するときは、三項演算子や`&&`使用できます。

```tsx
function Greeting({ isLoggedIn }: { isLoggedIn: boolean }) {
  return <p>{isLoggedIn ? '환영합니다!' : '로그인해 주세요.'}</p>;
}
```

JSXを作成するときは、次の規則を守ってください。

- 返すJSX要素は1つの親要素で囲みます。実際のDOM要素を追加したくない場合は、Fragment（`<>...</>`）を使用できます。
- すべてのタグは閉じる必要があります。内容のないタグは`<img />`, `<input />`のように書く。
- HTML属性名とは異なるJSX属性名を使用します。例えば`class`代わりに`className`, `for`代わりに`htmlFor`を使用します。
- 複数の要素からなるJSX`return`するときは、括弧で囲むことをお勧めします。必須のルールではありませんが、改行やインデントを変更するときにJavaScriptの自動セミコロン挿入で発生する可能性があるエラーを防ぎ、構造を読みやすくします。

```tsx
function Profile() {
  return (
    <section className="profile">
      <h2>홍길동</h2>
      <label htmlFor="email">이메일</label>
      <input id="email" />
    </section>
  );
}
```

##### 2.2.7.1 JSX変換と`React.createElement`

JSXはブラウザですぐに実行されないため、ビルドツールはJavaScriptに変換します。たとえば、過去のJSX変換方式では、`React.createElement`呼び出しに似たコードに置き換えました。

```tsx
const element = <h1 className="title">안녕하세요</h1>;
```

```js
const element = React.createElement(
  'h1',
  { className: 'title' },
  '안녕하세요',
);
```

これは変換原理を理解するための例です。最新のReactプロジェクトでは、自動JSX変換を使用することが多く、内部的に`react/jsx-runtime`の関数を使用するので、ソースコードで毎回`React.createElement`を直接書くか`React`JSXのためにインポートする必要はありません。

JSX変換結果を確認したい場合は、Babelの[オンラインコンバーター](https://babeljs.io/repl/)にJSXコードを入力してみてください。実際のプロジェクトでは、Viteはビルドプロセス中に自動的に変換します。

##### 2.2.7.2 JSXのエスケープ処理とHTML挿入注意

JSXのテキスト位置に文字列または値を入れると、ReactはデフォルトでそれをHTMLとして解釈せずにプレーンテキストとして表示します。このときHTML特殊文字をエスケープするので、ユーザー入力`<script>`同じタグで実行されないようにするのに役立ちます。

```tsx
const userInput = '<script>alert("hello")</script>';

function Message() {
  return <p>{userInput}</p>;
}
```

上記のコードは、文字列をタグとして実行せずに文字として表示します。 HTML文字列を実際の要素として挿入する必要がある特別な場合`dangerouslySetInnerHTML`を使用できます。

```tsx
function Article() {
  const html = '<strong>중요한 안내</strong>';

  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

`dangerouslySetInnerHTML`の値は`{ __html: 문자열 }`型のオブジェクトです。信頼できない入力をそのまま入れるとスクリプト挿入（XSS）の脆弱性が生じる可能性があるため、必要な場合でも入力を検証・浄化した後に使用し、一般的な画面出力にはJSXのテキストレンダリングを使用します。

##### 2.2.7.3 JSXでコメントを作成する

JSXの外側のJavaScript領域では、通常のJavaScriptコメントを書き、JSX要素の間にコメントを入れるときは、中括弧内にコメントを作成します。

```tsx
function Notice() {
  // JavaScript領域の注釈
  return (
    <section>
      {/* JSX中のコメント*/}
      <p>공지사항입니다.</p>
    </section>
  );
}
```

</details>

#### 2.2.8 コンポーネントの分離と組み合わせ

画面が大きくなると、1つのコンポーネントにすべてのJSXを作成するよりも、役割が明確な小さなコンポーネントに分けるほうが読みやすく管理しやすくなります。こうしてUIを分けることを**コンポーネントの分離**と言います。分離したコンポーネントは、親コンポーネントのJSXでタグのように配置して1つの画面で構成できます。**コンポーネントの組み合わせ**といいます。

```tsx
type GreetingCardProps = {
  name: string;
};

function PageHeader() {
  return <header><h1>React 학습 노트</h1></header>;
}

function GreetingCard({ name }: GreetingCardProps) {
  return (
    <section>
      <h2>환영합니다, {name}님!</h2>
      <p>오늘도 React를 함께 배워 봅시다.</p>
    </section>
  );
}

function PageFooter() {
  return <footer>학습을 응원합니다.</footer>;
}

function App() {
  return (
    <main>
      <PageHeader />
      <GreetingCard name="민지" />
      <PageFooter />
    </main>
  );
}
```

`App`はページの大きな構造を担当し、`PageHeader`, `GreetingCard`, `PageFooter`はそれぞれ担当するUIを表現します。`GreetingCard`は`name`をpropsに渡して他の名前でも再利用できます。このように、親コンポーネントは子コンポーネントを組み合わせ、必要なデータはpropsに渡します。 propsの詳細な使い方は[第3章「コンポーネント開発」](#3-컴포넌트-개발)で扱います。

最初からすべての要素を細かく分割する必要はありません。画面の一部が独立した役割を持っている、繰り返し使用されている、または別々に読んで修正するのに便利な場合は、コンポーネントに分離することをお勧めします。小さなコンポーネントが多すぎると、むしろ全体の構造を理解するのが難しくなる可能性があるため、役割と再利用性に基づいて適切なサイズを選択します。

</details>

### 2.3条件、分岐、繰り返し処理

#### 2.3.1 条件付きレンダリング

条件付きレンダリングは、条件の結果に基づいて画面に表示するJSXを選択する方法です。 JavaScriptの`if`ドアはJSXの外で使用でき、JSXの中では三項演算子`&&`を頻繁に使用します。

```tsx
type GreetingProps = {
  isLoggedIn: boolean;
};

function Greeting({ isLoggedIn }: GreetingProps) {
  if (!isLoggedIn) {
    return <p>로그인해 주세요.</p>;
  }

  return <p>환영합니다!</p>;
}
```

2つの結果のいずれかをJSX内で選択する場合は、三項演算子を使用できます。

```tsx
function LoginStatus({ isLoggedIn }: GreetingProps) {
  return <p>{isLoggedIn ? '로그인 상태' : '로그아웃 상태'}</p>;
}
```

```tsx
function Inbox({ unreadCount }: { unreadCount: number }) {
  return (
    <section>
      <h2>받은 편지함</h2>
      {unreadCount > 0 && <p>읽지 않은 메시지: {unreadCount}</p>}
    </section>
  );
}
```

どの方法を書くかは条件が複雑なのか、レンダリングする内容がどれくらいになるかによって選択し、複雑な条件は JSX 外で計算すると読みやすくなります。

#### 2.3.2 リストのレンダリング

配列に含まれるデータを画面に繰り返し表示するときは、通常`map()`で各データをJSX要素に変換します。リストが空のときの画面も条件付きで処理できます。

```tsx
type Course = {
  id: number;
  title: string;
};

const courses: Course[] = [
  { id: 1, title: '컴포넌트 기초' },
  { id: 2, title: '조건부 렌더링' },
];

function CourseList() {
  if (courses.length === 0) {
    return <p>강좌가 없습니다.</p>;
  }

  return (
    <ul>
      {courses.map((course) => (
        <li key={course.id}>{course.title}</li>
      ))}
    </ul>
  );
}
```

`filter()`で条件に合ったデータだけを推測した後`map()`で表示できます。`sort()`は配列自体の順序を変更するので、 state または共有中のソース配列を直接ソートしないようにコピーをソートします。

```tsx
const visibleCourses = courses
  .filter((course) => course.title.includes('렌더링'))
  .sort((a, b) => a.title.localeCompare(b.title));
```

上記の例では`filter()`は新しい配列を作成し、続いて呼び出した`sort()`はその新しい配列をソートするので、元の`courses`配列は変更されません。元の配列にすぐに`courses.sort(...)`を呼び出すのは避けてください。

`map()`結果で各項目が複数のJSX要素で構成されている場合は、Fragmentで囲むことができます。このときリスト項目を区別する`key`を指定するには、短縮文法人`<>...</>`代わりに`Fragment`を明示的に使用します。

```tsx
import { Fragment } from 'react';

function CourseDetails() {
  return courses.map((course) => (
    <Fragment key={course.id}>
      <h3>{course.title}</h3>
      <hr />
    </Fragment>
  ));
}
```

##### 2.3.2.1 リストレンダリングのキー

`key`は、Reactがリストの各項目を互いに区別し、項目が追加・削除・移動されたときにどの要素が変わったかを把握するために使用する特別な値です。リストをレンダリングするとき`map()`この返す最上位要素に`key`を指定する必要があります。

可能であれば、データに含まれる一意で信頼性の高い識別子（データベースIDなど）を使用してください。配列のインデックスは、項目の順序が変わったり、中間項目が追加・削除されるリストで適切なキーではありません。この場合、Reactは既存の項目と新しい項目を間違ってリンクして、入力値またはコンポーネントの状態が不適切な項目に残ることがあります。リストが固定されていて順序と項目が変わらない場合にのみ、インデックスをキーとして書き込むことを検討してください。

```tsx
{courses.map((course) => (
  <li key={course.id}>{course.title}</li>
))}
```

同じリスト内でキーは互いに異なる必要があり、レンダリングするたびに新しい値を作成してキーとして使用しないでください。`key`はReactがリストを管理するための値なので、コンポーネントの通常のpropに渡されません。コンポーネントの中でもIDが必要な場合`key`とは別に渡します。

</details>

<a id="3-컴포넌트-개발"></a>
<details>
<summary><big><big><strong>3. コンポーネント開発</strong></big></big>- 展開/折りたたみ</summary>

### 3.1 リレンダリングタイミング

リレンダリングは、Reactがコンポーネントを再実行して画面に表示する内容を新たに計算するプロセスです。通常、次のような場合に始まります。

1. **コンポーネントの state が変わった場合**  
state設定関数で値を更新すると、Reactはそのコンポーネントを再レンダリングします。新しい値が以前の値と同じであると判断した場合は、レンダリングをスキップすることもできます。
2. **親コンポーネントが再レンダリングされた場合**  
親が再レンダリングされると、子もデフォルトで再レンダリングされます。このとき、子は親が渡したpropsを受け取り、画面を再計算します。`memo`を使用すると、propsが同じ場合に子のレンダリングをスキップできますが、ステートやコンテキストの変更など、他の理由がある場合は再レンダリングできます。
3. **使用中のコンテキスト値が変わった場合**  
   `useContext()`でコンテキスト値を読み取るコンポーネントは、その値を提供するProviderの値が変わると再レンダリングされます。 Contextと`useContext()`の使用方法は[6.4節「useContext」](#64-usecontext-깊은-컴포넌트에-값-전달)で説明します。

**propsの変更は、親レンダリングとは別の開始原因ではなく、親が再レンダリングされたときに子に渡される値が異なる状況**と理解すれば簡単です。たとえば、親が再び実行され、子に渡す名前が変更された場合、子は新しい名前を使用して画面を再計算します。

再レンダリングは、画面全体を最初から再作成することを意味しません。 Reactは、コンポーネントが新しく計算した結果を以前の結果と比較し、実際に異なる部分のみをブラウザDOMに反映します。つまり、**コンポーネントの再実行**と**画面のすべての要素が再作成されること**は異なることです。

<a id="32-props"></a>
<details>
<summary><big><strong>3.2 props</strong></big>- 展開/折りたたみ</summary>

`props`(properties) は、親コンポーネントが子コンポーネントに渡す値を含むオブジェクトです。 JSXから`<Greeting name="민지" />`のように書くと`name`はpropの名前であり、`"민지"`はそのpropに渡す値です。 Reactはこの値を`{ name: '민지' }`型のオブジェクトとして`Greeting`に渡します。

```tsx
type GreetingProps = {
  name: string;
};

function Greeting(props: GreetingProps) {
  return <p>안녕하세요, {props.name}님!</p>;
}

function App() {
  return <Greeting name="민지" />;
}
```

この例では`GreetingProps`は渡されるオブジェクトの外観を調べるTypeScript型の名前であり、渡される値自体ではありません。`props`はコンポーネントが受け取ったオブジェクトです。`props.name`はそのオブジェクトから取り出した`name`値です。子は props を直接変更せず、値の変更は親が管理する state を更新して新しい props を渡す方法で処理します。次のセクションでは、propsのデータ型と構造分解、デフォルト値などについて説明します。

#### 3.2.1 propsのデータ型

propsには、文字列だけでなく、数値、ブール、配列、オブジェクト、関数など、さまざまなJavaScript値を渡すことができます。

```tsx
<UserCard
  name="민지"
  age={20}
  isActive={true}
  hobbies={['독서', '산책']}
  user={{ id: 1, role: 'admin' }}
/>
```

文字列props`name="민지"`のように引用符を使用できます。数値やブール、配列、オブジェクト、変数、関数などのJavaScript式を渡すときは、中かっこを使用します。

#### 3.2.2 props構造分解とデフォルト値

構造分解割り当ては、オブジェクトで指定されたプロパティの値を取り出し、同じ名前の変数に格納するJavaScript文法です。コンポーネントパラメータで使用すると、propsオブジェクトを受け取った後に必要な値を直接取り出して書き込むことができます。

```tsx
type GreetingProps = {
  name: string;
};

//propsオブジェクトをパラメータとして受け取り、その中で名前を構造分解します。
function Greeting({ name }: GreetingProps) {
  return <h2>안녕하세요, {name}님!</h2>;
}

function App() {
  //JSXでは、name propをGreetingコンポーネントに渡します。
  return <Greeting name="민지" />;
}
```

`App`銀`<Greeting name="민지" />`ロー`name`propを渡します。 React`Greeting`に渡すオブジェクトは`{ name: '민지' }`のような形です。パラメータの`{ name }`このオブジェクトから`name`プロパティを取り出してローカル変数`name`に入れるので、関数の中で`props.name`代わりに`name`として使用できます。  構造分解を使用しない場合`function Greeting(props: GreetingProps)`でオブジェクトを受け取った後`props.name`にアクセスできます。

propを省略したときに使用するデフォルト値も、パラメータの構造分解割り当てで指定できます。

```tsx
type GreetingProps = {
  name?: string;
};

function Greeting({ name = '손님' }: GreetingProps) {
  return <h2>안녕하세요, {name}님!</h2>;
}

function App() {
  return <Greeting />;
}
```

この例では`<Greeting />`銀`name`を渡さないので`name`はデフォルトです`'손님'`になります。デフォルトはpropが省略されているか、`undefined`の場合に適用されます。 Reactがすべてのpropsに共通のデフォルト値を定めておくわけではないので、コンポーネントに必要な値を直接指定します。

#### 3.2.3 関数propsとイベント処理

親コンポーネントは関数を props に渡し、子コンポーネントで親の動作を実行させることができます。イベント処理関数を渡すときは通常`onClick`, `onChange`, `onSave`ように`on`で始まる名前を使用します。

```tsx
type ActionButtonProps = {
  onAction: () => void;
};

function ActionButton({ onAction }: ActionButtonProps) {
  return <button onClick={onAction}>실행</button>;
}

function App() {
  function handleAction() {
    console.log('버튼을 눌렀습니다.');
  }

  return <ActionButton onAction={handleAction} />;
}
```

`onClick={handleAction}`クリックすると実行する関数を渡します。`onClick={handleAction()}`同様に括弧を付けるとレンダリング中に関数を直接呼び出すので注意します。 Reactイベントの種類と伝播、基本動作のキャンセルは[第4章「イベント処理」](#4-이벤트-처리)で詳しく説明します。

#### 3.2.4 children

JSXから`<Card>`同様に、コンポーネント名だけを包んだ部分を**オープンタグ**, `</Card>`のように名前の前に`/`を付けて閉じる部分を**閉じるタグ**と言います。 2つのタグの間に置いた内容は特別なpropです。`children`としてコンポーネントに渡されます。カードのように外観は同じで、中に入る内容だけが変わるUIを作成するときに便利です。

```tsx
import type { ReactNode } from 'react';

type CardProps = {
  //ReactNodeは、Reactがレンダリングできる内容を表すタイプです。
  children: ReactNode;
};

//children propで受け取った内容をカード内に表示します。
function Card({ children }: CardProps) {
  return <section className="card">{children}</section>;
}

function App() {
  // <Card>と</Card>間のJSXは子供に渡されます。
  return (
    <Card>
      <h2>공지사항</h2>
      <p>새로운 소식이 있습니다.</p>
    </Card>
  );
}
```

この例では`<Card>`が開くタグです。`</Card>`が閉じるタグ。タイトルと段落を2つのタグの間に作成したので、`children`に渡されます。`Card`コンポーネントは`{children}`カード`<section>`中に入れて画面に表示します。そのため、カードの外観は再利用しながら、中に入れる内容は使用する場所ごとに異なるように構成できます。

</details>

<a id="33-state-기본-usestate"></a>
<details>
<summary><big><strong>3.3 state 基本 useState</strong></big>- 展開/折りたたみ</summary>

state は、コンポーネントがレンダリングの間に記憶する値です。画面に影響を与える値をstateで管理すると、その値を更新したときにReactは新しい値で画面を再計算します。関数コンポーネントでは`useState`Hookでstateと更新関数を作成します。

```tsx
import { useState } from 'react';

function Counter() {
  //0 は、最初のレンダリングで使用する初期状態です。
  const [count, setCount] = useState(0);

  function handleClick() {
    //setterで次のstate値を要求します。
    setCount(count + 1);
  }

  return <button onClick={handleClick}>클릭한 횟수: {count}</button>;
}
```

`useState(0)`銀`[현재 state, state setter]`型の値を返します。配列構造分解による最初の値は`count`，2番目の値は`setCount`に入れます。`0`は、最初のレンダリング時に使用する初期値です。ボタンを押すと`setCount(count + 1)`この次の値を要求し、Reactが更新されました`count`でコンポーネントを再レンダリングします。 state変数は関数ではなく現在のレンダリングの値を含み、直接代入せずにセッターで更新します。 setterの名前は通常`set`後ろにstateの名前を付けます（例：`count`と`setCount`).

stateはその値を使用する最も近いコンポーネントによって管理されます。複数の子が同じ状態を共有する必要がある場合は、共通の親に状態を上げ、子が変更を要求すると、親は関数をpropsに渡すことができます。このパターンは[3.2.3 関数propsとイベント処理](#323-함수-props와-이벤트-처리)で扱った方法です。

#### 3.3.1 関数型更新

state を置き換えるとき、setter に新しい値を直接渡すか、前の state を受け取り次の値を返す関数を渡すことができます。古い値に基づいて新しい値を計算するときは、関数型更新を使用します。

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  function increaseFromCurrentRender() {
    //3回とも、現在のレンダリングの同じカウントに基づいて計算します。
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
  }

  function increaseWithUpdater() {
    //各関数は、前の更新の結果を引き継いで計算します。
    setCount((current) => current + 1);
    setCount((current) => current + 1);
    setCount((current) => current + 1);
  }

  return (
    <>
      <p>현재 값: {count}</p>
      <button onClick={increaseFromCurrentRender}>현재 값으로 세 번 증가</button>
      <button onClick={increaseWithUpdater}>함수형으로 세 번 증가</button>
    </>
  );
}
```

初期値`0`各ボタンを1回押すと、次のように動作します。

|方法|3 回の呼び出しが計算する値|画面に残る最終値|
| --- | --- | --- |
| `setCount(count + 1)` | `1`, `1`, `1` | `1` |
| `setCount(current => current + 1)` | `1`, `2`, `3` | `3` |

直接値を渡す方法は、3つの呼び出しがすべて同じレンダリングの`count`を使うので`1`を要求します。関数型更新は、前の更新の結果を次の関数が引き継ぐ`1`, `2`, `3`を順に計算します。これらの数字が画面にそれぞれ別々に表示されるわけではなく、ボタンを一度押した後に画面に表示される最終値がそれぞれ`1`と`3`です。次の例では、2つのボタンが同じです`count`を使用するので、結果を比較するときは各方式を初期値`0`で別々に実行する必要があります。

同じ方法を使用するボタンの初期値`0`で2回連続押したときの結果も比較してみます。 2つの方法はそれぞれ別々に実行した結果です。

|方法|最初のクリック|セカンドクリック|ダブルクリック後の最終値|
| --- | --- | --- | --- |
| `setCount(count + 1)` | `1`, `1`, `1`を求めて`1` | `2`, `2`, `2`を求めて`2` | `2` |
| `setCount(current => current + 1)` | `1 → 2 → 3` | `4 → 5 → 6` | `6` |

値を特定の数値に置き換えるように、以前のステートが必要ない場合`setCount(10)`同様に値を渡すこともできます。前の値に依存する計算、あるイベント内の連続更新には`setCount(current => ...)`形が適しています。

#### 3.3.2 Stateの不変性

オブジェクトや配列を state として使用するときは、既存の値を直接変更せず、変更した内容を含む新しいオブジェクトや配列を作成して setter に渡します。これをstateの不変性を守るという。

```tsx
type Profile = {
  name: string;
  city: string;
};

function ProfileCard() {
  const [profile, setProfile] = useState<Profile>({ name: '민지', city: '서울' });

  function changeCity() {
    //既存のオブジェクトを変更せずに、変更する値を含む新しいオブジェクトを作成します。
    setProfile((currentProfile) => ({ ...currentProfile, city: '부산' }));
  }

  return <button onClick={changeCity}>{profile.name}: {profile.city}</button>;
}
```

`{ ...currentProfile, city: '부산' }`は既存のプロパティをコピーします`city`のみ変更した新しいオブジェクトを作成します。逆に`profile.city = '부산'`同様に、既存のオブジェクトを直接変更して同じオブジェクトを再渡すと、Reactが変更を正しく検出できない可能性があります。配列も同じ原則で新しい配列を渡します。

```tsx
setItems((currentItems) => [...currentItems, newItem]);
setItems((currentItems) => currentItems.filter((item) => item.id !== targetId));
```

最初の例は既存の項目をコピーし、新しい項目を追加し、2番目の例は条件に合った項目だけを含む新しい配列を作成します。オブジェクト内のオブジェクトを置き換える場合でも、変更パスにあるオブジェクトをコピーして新しい値を作成する必要があります。

</details>

</details>

<a id="4-이벤트-처리"></a>
<details>
<summary><big><big><strong>4. イベント処理</strong></big></big>- 展開/折りたたみ</summary>

### 4.1 Reactイベントとハンドラ

イベントは、クリック、入力、キーボード操作など、ユーザーの動作がブラウザで発生したことです。 Reactでは、JSX要素に`onClick`, `onChange`同様にイベント名を指定し、実行する関数を渡して処理します。イベント名はキャメルケースとして書き込まれ、関数は呼び出さずに渡されます。

|イベントprop|発生する状況|
| --- | --- |
| `onClick` |要素をクリックしたとき|
| `onChange` |入力値が変更されたとき|
| `onSubmit` |フォームを送信するとき|
| `onKeyDown` |キーを押すと|
| `onFocus`, `onBlur` |要素にフォーカスが入ったりずれたりしたとき|

```tsx
function SaveButton() {
  function handleClick() {
    console.log('저장 버튼을 눌렀습니다.');
  }

  //onClickに実行する関数を渡します。
  return <button onClick={handleClick}>저장</button>;
}
```

`onClick={handleClick}`クリックすると実行する関数を渡します。`onClick={handleClick()}`同様に括弧を付けるとレンダリング中にすぐに呼び出されるので注意します。イベントハンドラには発生したイベント情報が伝達され、これを利用して入力値などを読み取ることができます。

### 4.2 イベントの伝播

イベントが発生した要素の外側の要素にも同じイベントハンドラがある場合、イベントは親要素に渡される可能性があります。これを**イベントの伝播**と言います。ネストされた要素では、この動作により、子クリックで親のハンドラも実行される可能性があります。

#### 4.2.1 キャプチャとバブルステップ

イベントは外側の要素から内側の要素に降りてくる**キャプチャステップ**を経た後、実際のイベント対象から外に上がる**バブルステップ**を経ます。 Reactの`onClick`は基本的にバブル段階で実行され、`onClickCapture`はキャプチャフェーズで実行されます。

```tsx
function ClickOrder() {
  return (
    <div
      onClickCapture={() => console.log('부모 캡처')}
      onClick={() => console.log('부모 버블')}
    >
      <button
        onClickCapture={() => console.log('자식 캡처')}
        onClick={() => console.log('자식 버블')}
      >
        클릭
      </button>
    </div>
  );
}
```

ボタンをクリックすると`부모 캡처 → 자식 캡처 → 자식 버블 → 부모 버블`順番に実行されます。`onClickCapture`は、キャプチャフェーズで最初に処理する必要があるロジックがある場合に使用します。

#### 4.2.2 `stopPropagation`に伝播をやめる

イベントが親ハンドラまで送出されないようにするには、ハンドラから`event.stopPropagation()`を呼び出します。

```tsx
function NestedClick() {
  return (
    <div onClick={() => console.log('부모 클릭 핸들러')}>
      <button
        onClick={(event) => {
          //クリックイベントが親要素に伝播しないようにします。
          event.stopPropagation();
          console.log('자식 클릭 핸들러');
        }}
      >
        부모 동작 없이 클릭
      </button>
    </div>
  );
}
```

ボタンを押しても子ハンドラのみが実行され、親ハンドラは実行されません。`stopPropagation()`はイベント配信を防ぐだけで、リンク移動などブラウザ基本動作までキャンセルしません。

### 4.3 `preventDefault`でデフォルトの動作をキャンセル

リンクの移動やフォームの送信など、ブラウザがデフォルトで実行する動作を防ぐには`event.preventDefault()`を使用します。

```tsx
function DetailLink() {
  return (
    <a
      href="/detail"
      onClick={(event) => {
        //リンクのデフォルトの移動動作をキャンセルします。
        event.preventDefault();
        console.log('이동 대신 다른 처리를 합니다.');
      }}
    >
      상세 보기
    </a>
  );
}
```

このリンクをクリックしても`/detail`に移動せずにハンドラのみが実行されます。`preventDefault()`はブラウザのデフォルト動作を防ぎ、`stopPropagation()`は、イベントが親に伝播するのを防ぎます。どちらも目的が異なり、必要に応じて一緒に使用できます。

</details>

<a id="5-폼"></a>
<details>
<summary><big><big><strong>5. フォーム</strong></big></big>- 展開/折りたたみ</summary>

フォームは、ユーザーが入力した値を収集して検証して送信するUIです。 Reactでは、入力値をstateで管理する制御コンポーネントとDOMに入力値を代入する非制御コンポーネントを使用できます。どの方法を選択するかは、入力値を画面ですぐに活用する必要があるか、フォームライブラリを書くかなどによって異なります。

<a id="51-폼-입력값-관리"></a>
<details>
<summary><big><strong>5.1 フォーム入力値の管理</strong></big>- 展開/折りたたみ</summary>

#### 5.1.1 targetとcurrentは何が違うのか？

`event.target`はイベントが実際に始まった要素であり、`event.currentTarget`は現在ハンドラが接続されている要素です。入力要素にハンドラを直接接続すると、両方とも通常その入力要素を指します。フォームでは、ハンドラが接続されている入力要素を明確に指す`currentTarget`を書くとタイプと動作がわかりやすいです。

|区分|制御コンポーネント|非制御コンポーネント|
| --- | --- | --- |
|入力値を保存| React state |DOM入力要素|
|入力値を読む| `event.currentTarget.value`など|提出時にref`current.value` |
|デフォルト| `value`または`checked` | `defaultValue`または`defaultChecked` |
|入力中に画面を反映|state が変わると再レンダリング|入力自体はstate更新を引き起こさない|

#### 5.1.2 制御コンポーネント

**制御コンポーネント**は入力値をReact stateに関連付けます。入力値が変わるたびにstateを更新するので、入力値に応じて画面を即座に切り替えたり検証したりするのに適しています。

```tsx
import { useState } from 'react';

function ControlledName() {
  const [name, setName] = useState('');

  return (
    <label>
      이름
      {/*valueはstateによって制御され、onChangeは新しい入力をstateに反映します。*/}
      <input
        value={name}
        onChange={(event) => setName(event.currentTarget.value)}
      />
      <p>입력 중: {name}</p>
    </label>
  );
}
```

`value={name}`は、入力要素に現在の状態を表示し、`onChange`ユーザーが入力した値`setName`としてstateに保存します。したがって、stateと入力ウィンドウの値が一緒に更新されます。

#### 5.1.3 非制御コンポーネント

**非制御コンポーネント**は入力値をDOMによって保持します。入力するたびにReact stateを更新せず、値が必要なときにrefを介して読み込みます。

```tsx
import { useRef } from 'react';
import type { FormEvent } from 'react';

function UncontrolledName() {
  //refは実際<input>要素を指し、最初はまだ接続されていない null です。
  const nameRef = useRef<HTMLInputElement>(null);

  //提出イベントが発生した要因は、<form>です。
  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    //ブラウザがフォームを送信し、ページを再度開くデフォルトの動作を防ぎます。
    event.preventDefault();
    console.log(nameRef.current?.value ?? '');
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        이름
        {/*defaultValueは初期入力値であり、refの型はHTMLInputElementです。*/}
        <input ref={nameRef} defaultValue="민지" />
      </label>
      <button type="submit">확인</button>
    </form>
  );
}
```

`defaultValue`は最初に表示する値で、ユーザーが変更した後はDOMの入力値が基準になります。チェックボックスに`defaultChecked`使用できます。 Reactがstateを介して入力値を制御しないことを意味し、コンポーネントが他の理由でレンダリングされるまでブロックするわけではありません。

</details>

<a id="52-입력-요소에-따른-폼-구현-예제"></a>
<details>
<summary><big><strong>5.2 入力要素によるフォームの実装例</strong></big>- 展開/折りたたみ</summary>

#### 5.2.1 入力要素をstateとして管理する

テキスト入力、複数行入力、選択ボックス、チェックボックスは、コントロールコンポーネントで作成したときにそれぞれ`value`または`checked`と`onChange`を接続します。チェックボックスの値は`value`ではなく`checked`から読みます。

```tsx
import { useState } from 'react';
import type { FormEvent } from 'react';

type ContactFormState = {
  name: string;
  message: string;
  topic: string;
  agreed: boolean;
};

function ContactForm() {
  const [form, setForm] = useState<ContactFormState>({
    name: '',
    message: '',
    topic: 'question',
    agreed: false,
  });

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    //送信後にページが更新されるブラウザのデフォルトの動作を防ぎます。
    event.preventDefault();
    console.log(form);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        이름
        <input
          value={form.name}
          onChange={(event) =>
            setForm((current) => ({ ...current, name: event.currentTarget.value }))
          }
        />
      </label>

      <label>
        문의 내용
        <textarea
          value={form.message}
          onChange={(event) =>
            setForm((current) => ({ ...current, message: event.currentTarget.value }))
          }
        />
      </label>

      <label>
        문의 종류
        <select
          value={form.topic}
          onChange={(event) =>
            setForm((current) => ({ ...current, topic: event.currentTarget.value }))
          }
        >
          <option value="question">질문</option>
          <option value="feedback">의견</option>
        </select>
      </label>

      <label>
        <input
          type="checkbox"
          checked={form.agreed}
          onChange={(event) =>
            setForm((current) => ({ ...current, agreed: event.currentTarget.checked }))
          }
        />
        개인정보 수집에 동의합니다.
      </label>

      <button type="submit">보내기</button>
    </form>
  );
}
```

各入力要素はstateの対応するフィールド`value`または`checked`に接続し、変更時に新しいstateオブジェクトを作成して更新します。フォーム提出時`handleSubmit`は現在の状態を使用できます。実際のサービスでは、提出前に必須入力と形式を検証し、サーバー要求の成功・失敗もユーザーに知らせる必要があります。

#### 5.2.2 ネストされたオブジェクトの状態の更新

フォームステート内にオブジェクトや配列が含まれていても、既存の値を直接変更しないで新しいオブジェクト・配列を作成します。たとえば、入れ子になったオブジェクトの1つのフィールドを置き換えるときは、変更するパスの各オブジェクトをコピーします。

```tsx
setForm((current) => ({
  ...current,
  address: {
    ...current.address,
    city: '부산',
  },
}));
```

#### 5.2.3 配列の状態の更新

Reactは、stateの変更を確認するときに古い値と新しい値の参照も比較します。配列を直接変更すると同じ配列オブジェクトが保持されるため、変更を検出できず、画面が更新されないことがあります。したがって、配列項目を追加・修正・削除するときは、元の配列を変更する`push()`代わりに、新しい配列を作成してstateに渡します。以下の例は`items`, `setItems`、各項目の`id`, `newItem`, `updatedItem`, `targetId`がすでに定義されているとします。

```tsx
//追加：既存のアイテムと新しいアイテムを含む配列を作成します。
setItems((current) => [...current, newItem]);

//修正：ターゲットアイテムのみを新しいオブジェクトに置き換えます。
setItems((current) =>
  current.map((item) => (item.id === updatedItem.id ? updatedItem : item)),
);

//削除：残す項目だけを含む新しい配列を作成します。
setItems((current) => current.filter((item) => item.id !== targetId));
```

#### 5.2.4 Immerでネストした状態を更新する

ネストされたオブジェクトを複数ステップコピーするコードが複雑になったら、Immerを使用できます。`use-immer`パッケージの`useImmer`は draft を直接修正するように作成しても変更された新しい state を作成します。

```tsx
import { useImmer } from 'use-immer';

type Profile = {
  name: string;
  address: { city: string };
};

function ProfileEditor() {
  const [profile, updateProfile] = useImmer<Profile>({
    name: '민지',
    address: { city: '서울' },
  });

  function changeCity() {
    //draft は、Immer が updater に提供する一時的な作業用オブジェクトです。
    //ここで修正した内容は、Immerが新しい不変状態として反映します。
    updateProfile((draft) => {
      draft.address.city = '부산';
    });
  }

  return <button onClick={changeCity}>{profile.address.city}</button>;
}
```

Immerのdraftは通常のstateオブジェクトではないので、この方法は`useImmer`の updater 内でのみ使用します。基本`useState`のオブジェクトや配列を直接変更しないでください。

</details>

<a id="53-react-hook-form"></a>
<details>
<summary><big><strong>5.3 React Hook Form</strong></big>- 展開/折りたたみ</summary>

#### 5.3.1 インストール

React Hook Formは、入力値の登録、フォームの送信、検証を支援するライブラリです。入力の多いフォームでは、各フィールドの状態と変更ハンドラを繰り返し作成することを減らすことができます。

Viteプロジェクトで使用するには、パッケージをインストールします。

```sh
npm install react-hook-form
```

#### 5.3.2 基本的な使い方

```tsx
import { useForm } from 'react-hook-form';

type SignupValues = {
  email: string;
  password: string;
};

function SignupForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<SignupValues>({
    defaultValues: { email: '', password: '' },
  });

  function onSubmit(values: SignupValues) {
    console.log(values);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label>
        이메일
        <input
          {...register('email', { required: '이메일을 입력해 주세요.' })}
          type="email"
        />
      </label>
      {errors.email && <p role="alert">{errors.email.message}</p>}

      <label>
        비밀번호
        <input
          {...register('password', {
            required: '비밀번호를 입력해 주세요.',
            minLength: { value: 8, message: '8자 이상 입력해 주세요.' },
          })}
          type="password"
        />
      </label>
      {errors.password && <p role="alert">{errors.password.message}</p>}

      <button type="submit">가입</button>
    </form>
  );
}
```

`register()`は各入力をReact Hook Formに登録し、`handleSubmit()`は提出時に検証され、成功した値`onSubmit`に渡します。このプロセスでは、フォームのメインページの移動も処理するため、例では別々に`preventDefault()`を呼び出しません。`errors`には検証失敗情報が含まれています。パスワード長の検証はユーザーの便宜のためであり、実際のセキュリティ検証はサーバーでも実行する必要があります。

</details>

</details>

<a id="6-hook-활용"></a>
<details>
<summary><big><big><strong>6. Hookの活用</strong></big></big>- 展開/折りたたみ</summary>

<a id="61-usestate-state와-세터"></a>
### 6.1 useState: state と setter

`useState`はレンダリングの間に保持する値を作成し、`[현재 값, 갱신 함수]`を返します。詳細な関数型更新と不変性[3.3節](#33-state-기본-usestate)を参照してください。

```tsx
const [count, setCount] = useState(0);
```

Hook はコンポーネントやカスタム Hook の最上位から呼び出し、条件文や繰り返し文の中では呼び出しません。

<a id="62-useeffect-외부-시스템과-동기화"></a>
### 6.2 useEffect: 外部システムとの同期

`useEffect`は、タイマー、イベントのサブスクリプション、ネットワーク接続など、React以外のシステムとコンポーネントを同期するために使用します。

```tsx
useEffect(() => {
  //外部システムと同期するタスク
}, [의존성]);
```

最初の引数は実行する関数であり、2番目の引数はその関数が使用するpropsやstateなどのレスポンシブ値の配列（依存性倍）です。
依存配列を省略すると、レンダリングがコミットされるたびに実行され、
`[]`これにより、最初の画面に表示された後に実行され、通常の再レンダリングには再実行されません。
`[value]`同様に値を入れると、最初に実行された後、その値が変わるたびに再実行されます。

Effectが返す関数は**クリーンアップ関数**です。クリーンアップとは、Effect が開始したタスクを終了または解放することです。たとえば、タイマーを起動した場合は、クリーンアップ関数でタイマーを停止します。

```tsx
useEffect(() => {
  const timer = setInterval(() => setCount((current) => current + 1), 1000);
  return () => clearInterval(timer);
}, []);
```

ReactはEffectを再実行する前に前のクリーンアップ関数を呼び出し、コンポーネントが画面から削除されたときにも呼び出します。開発環境Strict Modeでは、クリーンアップロジックを確認するために、初期設定とクリーンアップをさらに実行できます。

```tsx
import { useEffect, useState } from 'react';

function PageTitle({ title }: { title: string }) {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `${title}: ${count}`;
  }, [title, count]);

  return <button onClick={() => setCount((current) => current + 1)}>{count}</button>;
}
```

`document`はブラウザが提供するDOM APIで、Reactコンポーネントの外側のシステムです。この例では、ブラウザタブのタイトル（`document.title`）をReactの`title`propと`count`stateに合わせて同期します。 2つの値を依存配列に入れたので、最初に実行された後に2つのいずれかが変わると、Effectが再実行されます。



<a id="63-useref-렌더링과-분리된-값-참조"></a>
### 6.3 useRef: レンダリングと分離された値参照

`useRef`はレンダリングの間に保持されます`{ current }`オブジェクトを返します。 DOM要素を参照したり、タイマーIDのように画面に表示されない値を保持したい場合に使用します。`current`を置き換えても再レンダリングされないため、画面に表示する値はstateで管理します。 input refの例は[5.1.3節](#513-비제어-컴포넌트)を参照してください。

<a id="64-usecontext-깊은-컴포넌트에-값-전달"></a>
### 6.4 useContext: 深いコンポーネントに値を渡す

Contextは、いくつかのステップの下で必要な値をpropに引き続き渡すのを助けます。`useContext`は最も近い親Providerの値を読み取り、その値が変わるとそれを使用するコンポーネントが再レンダリングされます。

```tsx
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light');

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div className={theme}>도구 모음</div>;
}

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}
```

`Toolbar`は親Providerによって提供されています`"dark"`値を読む`<div className="dark">`をレンダリングします。 Contextは値を渡すだけで、クラスにスタイルを適用しません。暗い背景と明るい文字を表示するには、CSSルールを定義する必要があります。

```css
.dark {
  background-color: #222;
  color: white;
}
```

Contextは、テーマやログインユーザーのように、複数の深さで共有する値に書き込み、すべての状態を無条件に移動するわけではありません。

<a id="65-usereducer-복잡한-상태-갱신"></a>
### 6.5 useReducer: 複雑な状態の更新

`useReducer`は、関連する複数の状態変更規則をreducer関数の1つに集めます。`dispatch(action)`で更新します。状態遷移が複雑な場合や、複数のイベントが同じ状態を変更する場合に便利です。`useState`より簡単です。

<a id="66-성능-최적화-hook"></a>
### 6.6 パフォーマンス最適化フック

`useMemo`は計算結果を、`useCallback`は、関数を依存関係の値が変わるまで再利用します。パフォーマンスの問題が特定された計算や最適化された子コンポーネントに渡される値など、必要な場合にのみ使用します。不要なメモは、コードを複雑にする可能性があり、React Compilerを使用するプロジェクトでは手動の使用を減らすことができます。

<a id="67-useid-접근성-id-생성"></a>
### 6.7 useId: アクセシビリティIDの生成

`useId`入力要素と説明`htmlFor`, `id`, `aria-describedby`で接続する一意のIDを作成するときに使用します。リストの`key`を作るためのフックではありません。

<a id="68-우선순위가-있는-ui-업데이트"></a>
### 6.8優先順位のあるUIの更新

`useTransition`と`useDeferredValue`は、検索結果や大きなリストのように重い画面の更新を遅らせて入力など、緊急なUIが最初に反応するのに役立ちます。ネットワーク要求を一定時間遅延させるデバウンスとは異なる機能です。

<a id="69-react-19의-action-hook"></a>
### 6.9 React 19のアクションフック

React 19以降では`useActionState`で Action の結果と進捗状況を管理し、`useOptimistic`で、リクエストが完了する前に楽観的なUIを表示できます。プロジェクトのReactバージョンを確認し、その機能が必要な場合に使用します。

</details>

<a id="7-임베디드-컴포넌트"></a>
<details>
<summary><big><big><strong>7. 組み込みコンポーネント</strong></big></big>- 展開/折りたたみ</summary>

<a id="71-fragment"></a>
### 7.1 Fragment

Fragment は、複数の JSX 要素を実際の DOM に不要な親要素を追加することなく囲みます。短い表記`<>...</>`であり、`key`が必要な場合`Fragment`を明示的にインポートして使用します。

```tsx
import { Fragment } from 'react';

function CourseDetails() {
  return (
    <>
      <h2>React 기초</h2>
      <p>컴포넌트와 JSX를 배웁니다.</p>
    </>
  );
}

function CourseRows({ courses }: { courses: { id: string; title: string }[] }) {
  return courses.map((course) => (
    <Fragment key={course.id}>
      <h3>{course.title}</h3>
      <hr />
    </Fragment>
  ));
}
```

短縮表記では`key`を指定できません。リストのキーは[2.3.2.1節](#2321-리스트-렌더링의-key)を参照してください。

<a id="72-strictmode"></a>
### 7.2 StrictMode

`StrictMode`は、開発中のコンポーネントの潜在的な問題を見つけるために追加のチェックを実行するReactコンポーネントです。本番ビルドの動作や画面には影響しません。開発環境では、純粋でないレンダリングを見つけるためにコンポーネントをさらにレンダリングし、Effectとrefクリーンアップの欠落を見つけるために関連処理を再実行できます。

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

開発中にログやEffectが2回実行されるように見えても、チェックをオフにするよりもレンダリングを純粋に保ち、Effectのクリーンアップ関数を正しく作成したことを確認します。 Strict Modeが本番環境でEffectを2回実行するわけではありません。

<a id="73-profiler"></a>
### 7.3 Profiler

`Profiler`は、包んだコンポーネントツリーのレンダリング時間を測定するReactコンポーネントです。パフォーマンスの問題が疑われる領域を測定するために使用され、測定なしでパフォーマンスの最適化から適用されません。

```tsx
import { Profiler } from 'react';

function CoursePage() {
  return (
    <Profiler
      id="CourseList"
      onRender={(id, phase, actualDuration) => {
        console.log(`${id} ${phase}: ${actualDuration}ms`);
      }}
    >
      <CourseList />
    </Profiler>
  );
}
```

`onRender`は、包んだツリーのレンダリングがコミットされると呼び出されます。`actualDuration`は、その更新でツリーをレンダリングするのにかかった時間です。測定にはオーバーヘッドがあり、基本プロダクションビルドではプロファイリングが無効になっているため、開発中にReact Developer ToolsのProfilerも利用できます。

<a id="74-suspense"></a>
### 7.4 Suspense

`Suspense`は、子コンポーネントがロードのためにレンダリングをしばらく停止する間`fallback`UI を示す境界です。読み込みUIを表示する範囲を囲み、準備ができたら子画面を表示します。

```tsx
import { Suspense } from 'react';

function App() {
  return (
    <Suspense fallback={<p role="status">화면을 불러오는 중입니다...</p>}>
      <LazyCoursePage />
    </Suspense>
  );
}
```

`Suspense`はすべての非同期操作を自動的に検出しません。`lazy`で呼び出すコンポーネントや Suspense をサポートするフレームワーク・データローディング方式で動作します。`useEffect`中`fetch()`は Suspense を自動的に有効にせず、このコースではそれを直接ステータスとして扱います[7.7節](#77-로딩오류빈-결과-처리)）。ロードフォールバックとエラー画面も別々であり、エラー処理はError Boundaryなどで構成します。

<a id="75-컴포넌트-지연-로드하기"></a>
### 7.5 コンポーネント遅延のロード

`lazy()`は、コンポーネントコードを最初にレンダリングするときに呼び出すように指示します。最初の画面にすぐに必要とされない大きな画面や機能のコードを分割して呼び出すときに便利です。遅延ロード中は最も近い`Suspense`境界のフォールバックが表示されます。

```tsx
import { lazy, Suspense } from 'react';

const SettingsPage = lazy(() => import('./SettingsPage'));

function App() {
  return (
    <Suspense fallback={<p role="status">설정 화면을 불러오는 중입니다...</p>}>
      <SettingsPage />
    </Suspense>
  );
}
```

`lazy()`宣言はコンポーネントの外側に置きます。動的`import()`が返すモジュールはデフォルトのエクスポート（`default export`）としてReactコンポーネントを提供する必要があります。遅延ロードしたモジュールを読み込めなかったエラーは Suspense が処理しないため、Error Boundary などでエラー UI を別途用意します。

<a id="76-네트워크를-통해-데이터-가져오기"></a>
### 7.6 ネットワーク経由でデータをインポートする

ネットワーク要求は非同期操作です。ユーザークリックのように、特定のアクションに対する要求はイベントハンドラから開始され、画面に必要なデータを外部システムと同期させる要求は、Effectまたはフレームワークのデータロード機能で処理できます。 propsとstateで計算できる値を取得するためにEffectを追加しません。

`fetch()`はネットワークエラーには拒否されますが、404または500応答だけでは拒否されません。`response.ok`を確認する必要があります。

```tsx
async function fetchCourses() {
  const response = await fetch('/api/courses');
  if (!response.ok) {
    throw new Error(`강좌 요청 실패 (${response.status})`);
  }

  return response.json();
}
```

実際の応答データはTypeScript型宣言だけでは検証されないため、実行時にも応答の外観を確認する必要があります。リクエストキャンセル、ロード・エラー・空き結果表示まで含めた例は、[7.7節](#77-로딩오류빈-결과-처리)で扱います。アプリの規模が大きくなると、キャッシュ、冗長要求、および再検証を提供するフレームワークまたはデータ要求ライブラリが考慮されます。

<a id="77-로딩오류빈-결과-처리"></a>
### 7.7 ロード・エラー・空の結果処理

ネットワークからデータを取得する画面は、要求中、要求失敗、結果なし、データ表示状態を区別する必要があります。ロード中は進行中であることを知らせ、エラーは空の結果と区別メッセージを表示します。必要に応じて再試行機能も提供します。以下の例は`/api/courses`秋`{ id, title }`フォームのコース配列を返すとします。

```tsx
import { useEffect, useState } from 'react';

type Course = { id: string; title: string };
type LoadState =
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'success'; courses: Course[] };

function isCourseList(data: unknown): data is Course[] {
  return (
    Array.isArray(data) &&
    data.every(
      (item) =>
        item !== null &&
        typeof item === 'object' &&
        'id' in item &&
        typeof item.id === 'string' &&
        'title' in item &&
        typeof item.title === 'string',
    )
  );
}

function CourseList() {
  const [state, setState] = useState<LoadState>({ status: 'loading' });

  useEffect(() => {
    const controller = new AbortController();

    async function loadCourses() {
      try {
        const response = await fetch('/api/courses', { signal: controller.signal });
        if (!response.ok) {
          throw new Error(`강좌를 불러오지 못했습니다. (${response.status})`);
        }

        const data: unknown = await response.json();
        if (!isCourseList(data)) {
          throw new Error('서버 응답 형식이 올바르지 않습니다.');
        }

        setState({ status: 'success', courses: data });
      } catch (error: unknown) {
        if (controller.signal.aborted) return;
        setState({
          status: 'error',
          message: error instanceof Error ? error.message : '알 수 없는 오류가 발생했습니다.',
        });
      }
    }

    void loadCourses();
    return () => controller.abort();
  }, []);

  if (state.status === 'loading') return <p role="status">강좌를 불러오는 중입니다...</p>;
  if (state.status === 'error') return <p role="alert">{state.message}</p>;
  if (state.courses.length === 0) return <p>등록된 강좌가 없습니다.</p>;

  return (
    <ul>
      {state.courses.map((course) => (
        <li key={course.id}>{course.title}</li>
      ))}
    </ul>
  );
}
```

`LoadState`を判別ユニオンとして定義し、各画面状態に必要な値だけを持つようにしました。`fetch()`はネットワーク障害には拒否されますが、404・500などのHTTP応答だ​​けでは拒否されないため`response.ok`を確認してください。応答JSONは`unknown`として受け取り、外観を調べて、間違ったデータが通常の結果のように使用されないようにします。

Effectのクリーンアップ関数は`AbortController`でリクエストをキャンセルします。コンポーネントが消えた後は、結果を状態に反映せず、要求の失敗とキャンセルを区別します。実際のサービスでは、再試行、キャッシュ、冗長要求処理などが必要な場合があるため、データ要求ライブラリやフレームワーク機能を考慮します。この例のように、Effect 内から直接取得する要求は、それ自体で Suspense の読み込み画面を表示せず、ここでは状態に応じて UI を直接レンダリングします。

</details>

<a id="8-컴포넌트-개발에서의-스타일"></a>
<details>
<summary><big><big><strong>8. コンポーネント開発におけるスタイル</strong></big></big>- 展開/折りたたみ</summary>

コンポーネントスタイルは、別々のCSSファイル、CSSモジュール、CSS-in-JSライブラリなどで作成できます。 CSS-in-JSは、JavaScript / TypeScriptコードでスタイルを定義し、コンポーネントと共に管理する方法です。ライブラリごとにフレームワークのサポート、サーバーレンダリング設定、バンドルサイズと使用文法が異なるため、プロジェクト環境に合わせて選択します。

<a id="81-styled-jsx"></a>
### 8.1 Styled JSX

Styled JSXは主にNext.jsで使用されるCSS-in-JSツールです。コンポーネント内`<style jsx>`にCSSを作成すると、そのコンポーネントの範囲に適用されます。一般的なVite Reactプロジェクトにはデフォルトが含まれていないため、Next.js以外の環境では個別の設定と依存関係が必要です。

```tsx
function Greeting() {
  return (
    <section>
      <h2>안녕하세요</h2>
      <style jsx>{`
        h2 {
          color: navy;
        }
      `}</style>
    </section>
  );
}
```

コンポーネントスタイルの範囲を分離するのは簡単ですが、グローバルスタイルには別のグローバルスタイルの文法が必要です。 Next.js App Routerでサーバーレンダリングで使用する場合は、スタイルレジストリ設定が必要な場合があるため、フレームワークの公式ドキュメントを確認してください。

<a id="82-styled-components"></a>
### 8.2 styled-components

`styled-components`は、タグ付きテンプレートリテラルでCSSを作成し、スタイル付きのReactコンポーネントを作成するライブラリです。

```sh
npm install styled-components
```

```tsx
import styled from 'styled-components';

const Button = styled.button`
  padding: 0.5rem 1rem;
  border: 0;
  border-radius: 0.25rem;
  background: #2457a7;
  color: white;

  &:hover {
    background: #173d78;
  }
`;

function SaveButton() {
  return <Button>저장</Button>;
}
```

`Button`は実際`<button>`をレンダリングしながらリンクされたスタイルを適用します。 propsやThemeProviderを使用して、ステータスやテーマに応じてスタイルを変更することもできます。サーバーレンダリングを使用するフレームワークでは、スタイルの抽出と注入の設定が必要な場合があるため、そのフレームワークのインストール手順に従います。

<a id="83-emotion"></a>
### 8.3 Emotion

EmotionはCSSをJavaScriptで書くのを助けるCSS-in-JSライブラリです。 Reactでは`@emotion/styled`で styled-components に似たコンポーネントを作成でき、`@emotion/react`の`css`propで要素にスタイルを付けることもできます。ここでは設定が簡単です`@emotion/styled`方法を使用します。

```sh
npm install @emotion/react @emotion/styled
```

```tsx
import styled from '@emotion/styled';

const Message = styled.p`
  margin: 0;
  color: #444;
  font-weight: 600;
`;

function Status() {
  return <Message>저장되었습니다.</Message>;
}
```

Emotionは文字列テンプレートとオブジェクトスタイル、`css`propなど、いくつかの作成方法を提供します。`css`propはJSX変換設定が必要な場合があるため、プロジェクトのビルドツールとEmotionドキュメントを確認してください。 Next.js App Routerのように、サーバーコンポーネントのストリーミングを使用する環境では、ライブラリ固有のサポート状態と設定を最初に確認する必要があります。

3つの方法はすべてコンポーネント単位でスタイルを設定できますが、文法とフレームワークの統合方法は異なります。あるプロジェクトでは、特別な理由がなければ、スタイルツールを複数混在させるよりも、従来の方法と一貫性を維持します。

</details>

<a id="9-리액트-라우터"></a>
<details>
<summary><big><big><strong>9.リアクトルーター</strong></big></big>- 展開/折りたたみ</summary>

<a id="91-spa"></a>
### 9.1 SPA

SPA（Single-Page Application）は、最初に受け取ったHTML文書を保持しながら、JavaScriptが画面の必要な部分を更新する方法です。 React RouterはURLとReactコンポーネントを連結し、新しいHTML文書を毎回要求せずに画面を切り替え、ブラウザの後方・前方移動とアドレス共有をサポートします。サーバーは、アプリのパスに直接アクセスしてもアプリエントリ文書を返すように設定する必要があります。

<a id="92-라우터-없이-컴포넌트-배치"></a>
### 9.2 ルータなしのコンポーネントの配置

小さな画面では、状態に応じてコンポーネントを条件付きでレンダリングできます。

```tsx
import { useState } from 'react';

function App() {
  const [page, setPage] = useState<'home' | 'courses'>('home');

  return (
    <>
      <button onClick={() => setPage('home')}>홈</button>
      <button onClick={() => setPage('courses')}>강좌</button>
      {page === 'home' ? <h1>홈</h1> : <h1>강좌 목록</h1>}
    </>
  );
}
```

この方法では、ページのステータスがURLに反映されないため、アドレス共有やブラウザに戻ることを直接実装する必要があります。画面とパスを接続する必要があるアプリはルーターを使用します。

<a id="93-라우터를-사용해서-배치"></a>
### 9.3 ルータを使用した配置

この例では、React Router v7の宣言型APIを使用しています。パッケージをインストールしてアプリのトップに`BrowserRouter`を置いた後、`Routes`内にURLと画面をリンクする`Route`を宣言します。

```sh
npm install react-router
```

```tsx
// src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { BrowserRouter } from 'react-router';
import App from './App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    {/*アプリ全体でURLベースルーティングを使用できるように包みます。*/}
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
);
```

```tsx
// src/App.tsx
import { Route, Routes } from 'react-router';
import { Navigation } from './Navigation';

function App() {
  //現在のURLに合ったルートを選択してください。
  return (
    <>
      {/*共通のナビゲーションは、ルートによって変わるルートの外に置かれます。*/}
      <Navigation />
      <Routes>
        {/*ホームパスにホーム画面を接続します。*/}
        <Route path="/" element={<Home />} />
        {/*コースリストパスにリスト画面をリンクします。*/}
        <Route path="/courses" element={<CourseList />} />
        {/*：courseIdはURLから読み取るパスパラメータです。*/}
        <Route path="/courses/:courseId" element={<CourseDetail />} />
        {/*上記のパスと一致しない場合に表示するデフォルトのパスです。*/}
        <Route path="*" element={<p>페이지를 찾을 수 없습니다.</p>} />
      </Routes>
    </>
  );
}
```

`BrowserRouter`は、ブラウザのアドレスとルーティングステータスを関連付けます。`Routes`は現在のURLに合ったパスを見つけ、一致します`Route`の`element`をレンダリングします。`*`パスは、一致するパスがない場合に表示される画面です。インストール方法とインポートパスはReact Routerのバージョンによって異なりますので、プロジェクトバージョンの公式文書を確認してください。

stateで画面を直接変える方法は簡単ですが、URLと繋がらなければ画面アドレスの共有やブラウザの後ろ・前への移動を別途実装する必要があります。各画面を一意のURLで開き、ブラウザの履歴と連携するには`Route`としてURLと画面をリンクします。

<a id="94-경로-매개변수"></a>
### 9.4 パスパラメータ

パスの`:courseId`同様に、コロンで始まる部分はパラメータです。`useParams()`で値を読み取って、そのデータの詳細画面を表示できます。

```tsx
import { useParams } from 'react-router';

const courses = [
  { id: 'react-basics', title: 'React 기초' },
  { id: 'react-hooks', title: 'React Hooks' },
];

function CourseDetail() {
  const { courseId } = useParams();
  const course = courses.find((item) => item.id === courseId);

  if (!course) return <p>강좌를 찾을 수 없습니다.</p>;
  return <h1>{course.title}</h1>;
}
```

ルートパターン`/courses/:courseId`から`:courseId`は実際の値が入る桁を示します。実際のURL`/courses/react-basics`にはコロンがなく、`useParams()`は`courseId`値として`"react-basics"`を返します。パスパラメータは文字列なので、数値IDは変換と検証の後に使用されます。

<a id="95-link로-페이지-이동"></a>
### 9.5 Linkへのページ移動

`Link`はアプリ内でパスを移動するリンクです。クリックすると URL を置き換え、ドキュメント全体を再度要求しないようにルーターに移動します。現在のパスに適したアクティブスタイルを自動的に提供するわけではありません。アクティブ状態が必要なナビゲーションには`NavLink`を使用します。

```tsx
import { Link } from 'react-router';

function Home() {
  return <Link to="/courses">강좌 목록 보기</Link>;
}
```

アプリ外のサイトやダウンロードファイルなど、通常のブラウザ移動には`<a>`を使用します。

<a id="96-navlink로-현재-위치-표시"></a>
### 9.6 NavLinkで現在位置を表示

`NavLink`は`Link`同じように移動しながら、現在のURLとパスが一致することを知らせるリンクです。アクティブな状態に合わせてスタイルを変更しやすく、一致すればアクセシビリティのために`aria-current="page"`も設定されます。クリックすると`NavLink`それ自体がページコンポーネントをレンダリングするわけではありません。 URLが変わると`Routes`が一致する`Route`の`element`を表示します。

```tsx
// src/Navigation.tsx
import { NavLink } from 'react-router';

export function Navigation() {
  return (
    <nav>
      <NavLink to="/" end className={({ isActive }) => (isActive ? 'active' : '')}>
        홈
      </NavLink>
      <NavLink to="/courses" className={({ isActive }) => (isActive ? 'active' : '')}>
        강좌
      </NavLink>
    </nav>
  );
}
```

`isActive`秋`true`時`active`クラスが適用されます。ホームリンク`end`は`/`パスのみが正確にアクティブになり、他のパスでもホームリンクがアクティブになるのを防ぎます。
クラスが画面上の色や外観を変更するには、CSSルールも定義する必要があります。

公式文書：[React Router 宣言型ルーティング](https://reactrouter.com/start/declarative/routing).

</details>

<a id="10-포털"></a>
<details>
<summary><big><big><strong>10.ポータル</strong></big></big>- 展開/折りたたみ</summary>

<a id="101-portal로-dom-위치-분리하기"></a>
### 10.1 PortalでDOMの位置を分離する

Portalは、Reactコンポーネントツリーの子をDOM内の他の場所にレンダリングします。モーダルやツールチップのような親要素の`overflow`積み重ねの文脈に隠れて表示するときに便利です。 Portalでレンダリングしても、Reactツリーの子であることは維持され、Contextを使用でき、イベントはDOMの位置ではなくReactツリーに沿って伝播されます。

```tsx
import { createPortal } from 'react-dom';

function Modal({ onClose }: { onClose: () => void }) {
  return createPortal(
    <div className="modal-backdrop" onClick={onClose}>
      <section
        role="dialog"
        aria-modal="true"
        aria-labelledby="modal-title"
        onClick={(event) => event.stopPropagation()}
      >
        <h2 id="modal-title">알림</h2>
        <p>Portal로 document.body에 렌더링한 대화상자입니다.</p>
        <button onClick={onClose}>닫기</button>
      </section>
    </div>,
    document.body,
  );
}
```

`createPortal(children, domNode)`の2番目の引数として実際のDOMノード（`document.body`など）を渡します。背景をタップすると閉じ、ダイアログボックスの内部クリックは電波をブロックしました。実際のモーダルには、キーボードフォーカス管理、Escape処理などのアクセシビリティ動作も実装する必要があり、Portal自体はそれを自動的に提供しません。

<a id="102-error-boundary로-렌더링-오류-처리"></a>
### 10.2 Error Boundaryによるレンダリングエラーの処理

Error Boundaryは、サブコンポーネントのレンダリング中に発生したエラーをキャッチし、アプリ全体がクラッシュするのではなく、代替UIを表示する境界です。現在のReactでは、Error Boundaryはクラスコンポーネントとして実装されています。`getDerivedStateFromError`で fallback 状態を決めて`componentDidCatch`でエラーを記録できます。

```tsx
import { Component, type ErrorInfo, type PropsWithChildren } from 'react';

type ErrorBoundaryState = { hasError: boolean };

class ErrorBoundary extends Component<PropsWithChildren, ErrorBoundaryState> {
  state: ErrorBoundaryState = { hasError: false };

  static getDerivedStateFromError(): ErrorBoundaryState {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error('화면 렌더링 오류:', error, info.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return <p role="alert">화면을 표시하는 중 문제가 발생했습니다.</p>;
    }

    return this.props.children;
  }
}
```

エラーが隔離されたいサブ領域`<ErrorBoundary>`で包みます。境界を複数の場所に置くと、1画面のエラーがアプリ全体を置き換えないように範囲を分割できます。

```tsx
<ErrorBoundary>
  <CoursePage />
</ErrorBoundary>
```

Error Boundaryは子コンポーネントのレンダリングエラーを処理しますが、イベントハンドラで発生したエラー、通常の非同期操作のエラー、境界自体が発生したエラーは自動的にキャッチされません。このエラーは`try/catch`または要求状態処理など、発生した位置に合った方法で処理します。

注：[createPortal 公式ドキュメント](https://react.dev/reference/react-dom/createPortal), [Component 公式文書](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary).

</details>

<a id="11-리엑트-라이브러리-활용하기"></a>
<details>
<summary><big><big><strong>11. リエクトライブラリの活用</strong></big></big>- 展開/折りたたみ</summary>

Reactエコシステムには、UIをすばやく設定したり、コンポーネントを独立して開発したり、サーバーデータを管理したりするためのライブラリがあります。必要な機能とプロジェクトのReact・ビルドツール環境を確認して選択します。

<a id="111-mui-material로-ui-구성"></a>
### 11.1 MUI MaterialによるUIの設定

MUI Materialは、ボタン、入力、メニュー、ダイアログなどの再利用可能なUIコンポーネントとテーマシステムを提供するReactライブラリです。プロジェクトで一貫したデザインの画面をすばやく作成するときに活用できます。 MUIのデフォルトのスタイルエンジンはEmotionです。

```sh
npm install @mui/material @emotion/react @emotion/styled
```

```tsx
import Button from '@mui/material/Button';

function SaveButton() {
  return (
    <Button variant="contained" color="primary" onClick={() => console.log('저장')}>
      저장
    </Button>
  );
}
```

`variant`はボタンの形を、`color`はテーマの色の役割を選択します。 MUIコンポーネントはアクセシビリティ属性と対話を提供しますが、画面に適したラベルと使用フローはアプリで設定する必要があります。 ReactとReact DOMはMUIのピア依存性なので、プロジェクトにインストールする必要があります。

公式文書：[MUI Materialのインストール](https://mui.com/material-ui/getting-started/installation/), [Button](https://mui.com/material-ui/react-button/).

<a id="112-storybook에서-컴포넌트-개발"></a>
### 11.2 Storybookでのコンポーネントの開発

Storybookは、コンポーネントをアプリの残りの画面と分離して実行し、複数の入力値に応じたUIの状態を確認・文書化する開発ツールです。 ReactとViteを使用するプロジェクトでは、プロジェクトルートで初期化コマンドを実行します。

```sh
npx storybook@latest init
```

初期化が完了すると、Storybookはプロジェクトに追加したスクリプトとして実行します。デフォルト設定では`npm run storybook`として開発サーバーを起動し、`npm run build-storybook`として静的結果を構築します。

Storyファイルは、コンポーネントの基本情報（meta）と個々の状態（story）をエクスポートします。次の例は`Button`コンポーネント`label`と`disabled`propsを受け取るとします。

```tsx
// src/components/Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react-vite';
import { Button } from './Button';

const meta = {
  title: 'Components/Button',
  component: Button,
  args: { label: '저장' },
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: { disabled: false },
};

export const Disabled: Story = {
  args: { disabled: true },
};
```

各ストーリーの`args`はコンポーネントpropsに渡されます。 Storybook画面でコンポーネントの状態を独立して確認し、Controlsが設定されている場合はpropsを切り替えて動作を確認できます。 Storyファイルは通常、実際のアプリ画面の一部ではなく、開発・文書化ツールで使用します。

公式文書：[Storybookを始めよう](https://storybook.js.org/docs/get-started/install), [ストーリーを書く](https://storybook.js.org/docs/writing-stories).

<a id="113-tanstack-query로-서버-상태-관리"></a>
### 11.3 TanStack Queryでサーバーの状態を管理する

TanStack Queryは、以前の名前がReact Queryのサーバー状態管理ライブラリです。サーバーから取得したデータの要求、キャッシュ、同期、および更新を管理します。入力ウィンドウの値や開いているかどうかなどのクライアントUIステータスを管理する`useState`と目的が異なります。

```sh
npm install @tanstack/react-query
```

アプリ`QueryClientProvider`で囲むと、サブコンポーネントでquery機能を使用できます。

```tsx
// src/main.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { createRoot } from 'react-dom/client';
import App from './App';

const queryClient = new QueryClient();

createRoot(document.getElementById('root')!).render(
  <QueryClientProvider client={queryClient}>
    <App />
  </QueryClientProvider>,
);
```

`useQuery`は`queryKey`でデータを識別し、`queryFn`にインポートします。以下の例では、リクエスト・エラー・空き結果・成功画面を区別します。

```tsx
import { useQuery } from '@tanstack/react-query';

type Course = { id: string; title: string };

async function fetchCourses(): Promise<Course[]> {
  const response = await fetch('/api/courses');
  if (!response.ok) {
    throw new Error(`강좌 요청 실패 (${response.status})`);
  }
  return response.json();
}

function CourseList() {
  const { data, isPending, isError, error } = useQuery({
    queryKey: ['courses'],
    queryFn: fetchCourses,
  });

  if (isPending) return <p role="status">강좌를 불러오는 중입니다...</p>;
  if (isError) return <p role="alert">{error.message}</p>;
  if (data.length === 0) return <p>등록된 강좌가 없습니다.</p>;

  return (
    <ul>
      {data.map((course) => (
        <li key={course.id}>{course.title}</li>
      ))}
    </ul>
  );
}
```

同じ`queryKey`を使用する要求の結果は、QueryClientがキャッシュして再利用できます。実際のAPIレスポンスのデータ形状はTypeScript宣言だけでは検証されないため、ランタイム検証も考慮します。ロード・エラー・空き結果処理と応答検証の詳細は[7.7節](#77-로딩오류빈-결과-처리)を参照してください。

公式文書：[TanStack Queryの概要](https://tanstack.com/query/latest/docs/framework/react/overview), [クイックスタート](https://tanstack.com/query/latest/docs/framework/react/quick-start).

</details>

<a id="12-테스트"></a>
<details>
<summary><big><big><strong>12. テスト</strong></big></big>- 展開/折りたたみ</summary>

テストは、コードが要件どおりに動作することを確認する方法です。ユニットロジックから実際のブラウザのユーザーフローまで、目的に合ったレベルでチェックします。

### 12.1 テストの種類

- **ユニットテスト**：小さな関数またはモジュールが期待した結果をもたらすかどうかを確認します。
- **統合テスト**：コンポーネントとステータス、イベントなど、さまざまな部分が一緒に動作することを確認します。
- **E2Eテスト**：実際のブラウザでユーザーのコアフローが機能していることを確認してください。

Reactコンポーネントテストは画面とユーザーの動作を確認するため、統合テストの性質も持つことができます。テストレベルの境界は絶対的ではありません。

### 12.2 テストツールの選択

- **Jest または Vitest**：テストを実行して結果を検証するフレームワーク。既存のプロジェクトツールを維持するか、ViteプロジェクトでVitestを選択できます。
- **React Testing Library**：コンポーネントを画面にレンダリングしてユーザーの視点で確認するのに役立つツールです。
- **Playwright**：実際のブラウザでユーザーフローを確認するE2Eテストツールです。サイプレスも代替として使用できます。
- **Mock Service Worker (MSW)**：ネットワーク応答を模擬してAPIの成功・エラー状況をテストするのに役立ちます。

公式文書：[Jest](https://jestjs.io/docs/getting-started), [Vitest](https://vitest.dev/guide/), [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/), [Playwright](https://playwright.dev/docs/intro), [MSW](https://mswjs.io/docs/).

### 12.3 実務でテストを選ぶ

ユニット・統合テストは複数の動作を素早く確認し、E2Eテストは重要なユーザーフローをブラウザで検証します。すべての動作をE2Eでチェックするよりも、重要度とリスクに応じて適切なレベルを選択してください。

- 内部実装よりも要件とユーザーが確認する結果をテストします。
- 重要なテストをCIで実行し、変更による回帰を確認します。
- カバレッジは参考指標と見なされ、重要な動作を正しく検証するかどうかがわかります。

</details>