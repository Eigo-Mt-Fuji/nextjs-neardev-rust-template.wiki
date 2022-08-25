## 前提

- AWS特化。
  - https://github.com/Eigo-Mt-Fuji/efg-ansible-cloudformation-2017
  - https://github.com/Eigo-Mt-Fuji/portfolio-2018
    - https://github.com/Eigo-Mt-Fuji/cloudformation-template
  - https://github.com/Eigo-Mt-Fuji/efg-terraform-2019
    - https://github.com/Eigo-Mt-Fuji/efg-terraform-aws-account-mng
    - https://github.com/Eigo-Mt-Fuji/efg-terraform-aws-budget-mng
    - https://github.com/Eigo-Mt-Fuji/efg-terraform-ssm-automation
    - https://github.com/Eigo-Mt-Fuji/efg-terraform-bi
  - https://github.com/Eigo-Mt-Fuji/efg-ansible-cloudformation-2020
  - https://github.com/Eigo-Mt-Fuji/efg-terraform-2021
  - https://github.com/Eigo-Mt-Fuji/portfolio-2022/tree/main/playground
    - https://github.com/Eigo-Mt-Fuji/fx-report
    - https://github.com/Eigo-Mt-Fuji/fx-report-api

## Architecture

- https://github.com/Eigo-Mt-Fuji/portfolio-2021/blob/main/docs/infra-2018.pdf
- https://github.com/Eigo-Mt-Fuji/portfolio-2021/blob/main/docs/infra-2019.pdf
- https://github.com/Eigo-Mt-Fuji/portfolio-2021/blob/main/docs/infra-2020.png
- https://github.com/Eigo-Mt-Fuji/portfolio-2021/blob/main/docs/infra-2021.pdf
- https://github.com/Eigo-Mt-Fuji/fx-report/wiki/2_%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3
- https://github.com/Eigo-Mt-Fuji/awesome-1st-contract#%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3%E6%A7%8B%E6%88%90

## API

### GraphQL

- AppSync
  - 特徴
    - データアクセス志向な API 設計
    - サブスクリプション通信可能
    - GraphQL のスキーマにデータアクセスのバリデーション定義が可能
    - スキーマ定義と連携したキャッシュを設定可能
    - Cognito のユーザープールグループと連携した API アクセス制限が可能
    - VTL でプログラミングレスで API構築可能（ メリデメあります… ）
    - フロントエンドと MQTT通信を提供してくれる（ リアルタイム通信が容易に可能 ）
    - Cognito ユーザープールと認証連携
  - GraphQL の開発フロー
    - デザイン起点設計
    - 画面仕様（デザイン）を作成
    - 画面仕様からデータソース（DynamoDB）を作成
    - データアクセスの GraphQL 及びマッピングテンプレートを作成
  - GraphQLクライアント
    - Amplify
      - AWS推奨
    - AppSyncSDK
      - メリット(特徴)
        - AppSyncSDK は Apollo を拡張したライブラリ
        - Apollo に対して知見が高ければ AppSyncSDK を使用するのも１つ
        - SSR したい、SSR が重要なアプリケーションで使う
      - デメリット
        - マッピングテンプレートの記述が独特なため慣れるまで大変
        - CRUD への単体テストが書きにくい
  - 監視設定
    - リクエスト総数
    - エラー数
    - レイテンシ
    - キャッシュヒット率
      - evictions - キャッシュで保持できる容量を超えて新しいデータを保存しようとした
      - cacheHit - メモリに目当てのデータが存在する確率あるいは割合
      - cacheMissed
      - currItems
      - reclaimed
