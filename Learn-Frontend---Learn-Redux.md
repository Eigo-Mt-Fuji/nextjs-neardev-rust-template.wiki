## Frontend設計・実装ツリー

### UI部品

- UIライブラリ
  - React-Bootstrap
  - Semantic UI
  - Styled Components
  - material-ui

- コンポーネント種別 Material UIで学ぶコンポーネント種別リスト https://high-career.jp/2022/03/08/material/
  - Layout: レイアウトのためのコンポーネント 

   |Component|Description|
   |:----:|:----|
   | Box | ほとんどのCSSユーティリティが必要とするラッパーコンポーネントとして使うことができます。componentプロパティを設定することにより、生成するタグをdivとspanで切り替えることができます |
   | Container | コンテンツを中央揃えにするコンポーネントで、最も基本となります。流動的コンテナと段階的コンテナの2種類を生成することができます |
   | Grid | 画面を格子状に分割して、組み合わせることでレイアウト全体に一貫性を持たせているレスポンシブレイアウト。Material Designでは12列のレイアウトに基づく |
   | Stack | スタックはレイアウトを管理するコンポーネントです。直下の子要素が管理対象。垂直または水平に並べる。子要素同士の間に余白や仕切りをつける |
   | Image List | イメージリストはグリッド状に整頓された画像を表示するコンポーネント。基本となる全ての画像が同じ大きさで表示されるリストの他、特定の画像を強調して表現することも可能 |

  - Inputs: 入力のためのコンポーネント 

| Component | Description | 
|:----:|:----| 
| Autocomplete | オートコンプリートはオプション値を選択することのできるコンポーネントで、選択肢をテキストボックスに入力された値で絞り込むことができます。| 
| Button | ボタンはユーザが実行できる行動を伝達するためのコンポーネントです。モーダルウィンドウの「閉じる」ボタンやフォームの「送信」ボタンが主な例と言えるでしょう。| 
| Button Group | ButtonGroupコンポーネントでは、関係しているボタンをグループ化できます。グループ化するボタンはButtonGroupコンポーネントの直下の子要素である必要があります。| 
| Checkbox | チェックボックスは選択肢の中から複数のものを選ぶことができます。| 
| Floating Action Button | フローティングアクションボタンとは画面の定位置に表示されるボタンです。通常は円の中にアイコンを用いたデザインが使われ、コンテンツの一番前面に浮かんだように表示されています。| 
| Radio button | ラジオボタンは複数の選択肢の中から1つだけ選ぶことができます。| 
| Rating | Ratingsはコンテンツの管理者に対してユーザの評価を送るためにあります。管理者の意見や体験したことに対して、ユーザは星の数で自分の評価をつけられます。| 
| Select | セレクトコンポーネントはリストの中からユーザが選択した情報を収集するために使われます。ユーザはプルダウンメニューで選択肢を確認し、選択することができます。| 
| Slider | スライダーは特定の範囲の中から値を設定するためのコンポーネントです。音量の設定をするときに提供されていることが多いと言えます。| 
| Swetch | スイッチはひとつの設定でオンオフの状態を切り替えます。| 
| Text field | テキストフィールドはテキストを入力および編集することのできるコンポーネントです。| 
| Transfer List | 転送リストは、1つ以上のアイテムをリスト間で移動することのできるコンポーネントです。| 
| Toggle Button | トグルボタンは関連するオプションをグループ化できます。グループ化されたオプションは1つだけ選択することが可能なもの、複数のオプションを選択することが可能なものがあります。|


  - Navigation: ナビゲーションに関するコンポーネント 
  - Surfaces: 任意のコンポーネントを載せるためのコンポーネント
  - Utils: 各種の便利なコンポーネント
  - Feedback: フィードバックのためのコンポーネント
  - Data Display: データ表示のためのコンポーネント
  - Utils: 各種の便利なコンポーネント

- スタイリングライブラリ
  - Emotion CSS
  - Tailwind CSS
  - Plain CSS

- インテグレーション
  - プロトコル
    - GraphQL
    - RESTful
    - gRPC
    - Websockets
  - サービス
    - Auth0
    - GraphCMS
    - GoogleAnalytics
    - SmartContracts
- 状態管理
  - React.useContext
    - 「部分再描画頻度」が低いアプリケーションに最適
    - サーバーサイドから得られた値を表示するだけ、という場合は特に効果が高い
    - そもそもSPAサイトでグローバル状態管理が前提として発生しない場合の、緊急対処法としても有効(※妥協)
  - React-Redux
    - 広く利用されるReduxフレームワークのReact版。最近はReact Hooksの台頭により棲み分けが進む(衰退..?)
    - 大規模なアプリケーションに適しているとの声。
      - 一連の概念を把握するのに一定の壁がある。Action,Dispatcher,Store(Reducer/State)。
    - redux-saga
  - Recoil(Facebook製のReact状態管理ライブラリ)
    - React公式の、実験段階の、状態管理ライブラリ。
      - モチベーション https://recoiljs.org/docs/introduction/motivation
        - Reactに搭載されるのstateおよびcontextの課題解決
          - Component state can only be shared by pushing it up to the common ancestor(共通の祖先にプッシュすることによってのみ共有できます)
            - but this might include a huge tree that then needs to re-render.
          - not an indefinite set of values each with its own consumers
            - 不定値の集合とは?
              - 変数に値が代入なければ, 当然その変数にどのような値が入っているかわからない
            - difficult to code-split the top of the tree (where the state has to live) from the leaves of the tree
              - 枝葉の要素がstateを使用してる場合上位層のコードを分割しづらい
    - MobX - https://mobx.js.org/README.html
      - principle that the most commonly used concepts are introduced before specialized information. This applies to the headings in the table of concepts as well as the pages under those headings.
        - Observable state
        - Actions
        - Computeds
        - Reactions
    - jotai - https://jotai.org/
      - Jotai takes a bottom-up approach to React state management with an atomic model inspired by Recoil
- 状態管理とアプリケーション要件・特性
  - Read要件
    - 「Read要件」の多いアプリケーション
      - ニュースサイトなどのメディア媒体
      - 画面単位で責務が切り替わるショッピングサイト
      - 技術ブログなど
  - Write要件
    - 「Write要件」の多いアプリケーション
      - SaaS のダッシュボード
      - ユーザー編集の伴うアプリケーション
      - 社内インナーツール
  - アプリケーション特性の確認
    - 部分再描画頻度

## ライブラリ選定軸 

- [freecodecamp.org - the-12-things-you-need-to-consider-when-evaluating-any-new-javascript-library-3908c4ed3f49](https://www.freecodecamp.org/news/the-12-things-you-need-to-consider-when-evaluating-any-new-javascript-library-3908c4ed3f49) 
- [個人和訳 - qiita](https://qiita.com/rana_kualu/items/6e5a9b3bf7f9236ac3c6#features)

  - Features - 特徴: A: これまでできなかったことができるようになった。 / B: 同じことをより良くできるようになった。 / C: 今よりもできることが減った。
  - Stability - 安定性 A: バグが少なく、デバッグや開発が容易になった。 / B: ソフトウェアの安定性には影響しなかった。 / C: 導入したことによってバグが増えた。
  - Performance - パフォーマンス・処理性能 A: 軽量、読み込みが軽い、パフォーマンスが向上した。 / B: パフォーマンスには影響しなかった。 / C: 導入したことによって遅くなった。
  - Package Ecosystem - 周辺エコシステム
  - Community - ライブラリの開発・運営を支えるコミュニティ
  - Learning Curve - 学習コストラーニングカーブ
  - Documentation - ドキュメンテーション
  - Tooling - 整備された開発ツール
  - Track Record - 実績
  - Team - 開発者の組織・体制。そのライブラリの背後に誰がいるか
  - Compatibility - 互換性
  - Momentum - 勢い
 
  - Price/License
    - 利用料金
    - ライセンス

  - パッケージサイズ
  - 処理速度
  - メンテナンス頻度
  - 利用プロダクト数

## Redux理解

- Redux設計のコツを理解する
    - Redux Fundamentals - how Redux works - https://redux.js.org/tutorials/fundamentals/part-1-overview
        - Part1: Minimal Redux Example
            - Point
                - `reducer` function
                  - The reducer receives two arguments
                    - `current state` 
                      - with initialState as the default value.
                        - When the Redux app starts up, we don't have any state yet
                          - so we provide the initialState as the default value for this reducer
                    - `action` object 
                      - describing what happened.

            - Prerequirements
                - Familiarity with HTML & CSS.
                - Familiarity with ES6 syntax and features
                - Understanding of the array and object spread operators
                - Knowledge of React terminology: JSX, State, Function Components, Props, and Hooks
                - Knowledge of asynchronous JavaScript and making AJAX requests
                - React DevTools Extension for Chrome https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi/related?hl=en
                - Redux DevTools Extension for Chrome https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd/related?hl=en
        - Part2: Redux Concept DataFlow
        - Part3: State, Actions, and Reducers
        - Redux Toolkit to simplify things
    - Redux公式が紹介している設計方針・他のサービスではどのように設計しているのか- https://blog.recruit.co.jp/rls/2019-12-20-dissecting-redux-store/
        - Storeの設計変更は影響範囲が大きく難しいため、Storeの設計は重要
            - Redux公式が紹介している設計方針(Recipes)
            - 以下のような3つのdataを作るのが基本 https://redux.js.org/usage/
                - Domain data
                - アプリケーションが表示したり変更したりするデータ
                    - e.g. TODOアプリなら、todo/doing/done
                - App state
                - アプリケーション独自の振る舞いのためのデータ
                    - e.g. データの選択状態やデータフェッチのローディング状態
                - UI state
                - 現在の表示方法のためのデータ
                    - e.g. モーダルが開かれているかどうか
            - 他のサービスではどのように設計しているのか
            - 有名なWebサービスの中からReduxを使っているサービスを探してStoreの中を調べる
    - reduxのstate設計の話 
        - https://www.slideshare.net/ayatas0623/reduxstate-129830690
    - 個人的な関心
        - store/reducerの関数命名
        - stateの粒度・単位
        - スタンダードなディレクトリ構成

## React-Reduxやってみる

- Next.jsで

### Requirements

- The UI should consist of three main sections:
  - An input box to let the user type in the text of a new todo item
  - A list of all the existing todo items
  - A footer section that shows the number of non-completed todos, and shows filtering options

- Todo list items should have 
  - a checkbox that toggles their "completed" status. 
  - be able to add a color-coded category tag for a predefined list of colors.
  - be able to delete todo items.

- The counter should pluralize the number of active todos: "0 items", "1 item", "3 items", etc

- There should be buttons 
  - to mark all todos as completed, and
  - to clear all completed todos by removing them

- There should be two ways to filter the displayed todos in the list:
  - Filtering based on showing 
    - "All", "Active", and "Completed" todos
  - Filtering based on selecting
    - one or more colors, and showing any todos whose tag that match those colors
