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
