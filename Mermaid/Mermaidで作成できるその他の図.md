# Mermaidで作成できるその他の図

## 1. この資料について

[Mermaidでよく使う図の解説](Mermaidでよく使う図の解説.md)では、フローチャートやシーケンス図など、学習や設計でよく使う図を解説しています。

この資料では、Mermaidで作成できるその他の図を、用途と記法の名前とともに紹介します。すべての図を詳しく覚える必要はありません。説明したい内容に合う図が見つかったときに、公式ドキュメントで詳しい文法を確認するとよいでしょう。

> 図の種類や記法はMermaidのバージョンによって変わることがあります。特に`beta`が付く記法や新しい図は、利用するMarkdown環境が対応しているか確認してください。

## 2. 時間・計画を表す図

### タイムライン（timeline）

歴史上の出来事、製品のリリース、プロジェクトの節目などを時系列で表します。

```mermaid
timeline
    title プロジェクトの主な出来事
    2026-04 : 要件整理
    2026-05 : 画面設計
    2026-06 : 実装開始
    2026-07 : ベータ版公開
```

### カンバン（kanban）

作業を「未着手」「作業中」「完了」のような列に分け、タスクの状態を管理します。

```mermaid
kanban
    Todo
        task1[要件を整理する]
        task2[画面を設計する]
    In progress
        task3[APIを実装する]
    Done
        task4[リポジトリを作成する]
```

## 3. 数値・割合を表す図

### クアドラント図（quadrantChart）

2つの軸を使って、項目を4つの領域に分類します。製品比較や優先順位付けに向いています。

```mermaid
quadrantChart
    title 機能の優先順位
    x-axis 実装コストが低い --> 実装コストが高い
    y-axis 効果が低い --> 効果が高い
    quadrant-1 重点検討
    quadrant-2 早く実装
    quadrant-3 後回し
    quadrant-4 効果を再検討
    検索機能: [0.25, 0.80]
    通知機能: [0.70, 0.65]
```

### サンキー図（sankey-beta）

エネルギー、費用、ユーザー数などの「量の流れ」を表します。どこからどこへ、どれくらい流れたかを確認できます。

```mermaid
sankey-beta
    Input,Process A,40
    Input,Process B,60
    Process A,Output,40
    Process B,Output,60
```

### XYチャート（xychart-beta）

棒グラフや折れ線グラフで、数値の変化を表します。

```mermaid
xychart-beta
    title "月別アクセス数"
    x-axis [April, May, June, July]
    y-axis "アクセス数" 0 --> 100
    bar [35, 50, 65, 80]
    line [35, 50, 65, 80]
```

### レーダーチャート（radar）

複数の評価項目を軸にして、能力や特徴のバランスを比較します。

```mermaid
radar-beta
    axis Requirements, Design, Implementation, Testing, Documentation
    curve beginner["Beginner"]{3,4,5,2,3}
    curve experienced["Experienced"]{5,4,3,5,4}
    graticule polygon
```

### ツリーマップ（treemap）

階層構造と、各項目の大きさを同時に表します。フォルダー容量や予算の内訳などに使えます。

```mermaid
treemap-beta
    "プロジェクト"
        "アプリ" : 60
        "テスト" : 25
        "ドキュメント" : 15
```

## 4. システムや構造を表す図

### アーキテクチャ図（architecture）

システムを構成するサービスやデータストアと、その接続関係を表します。

```mermaid
architecture-beta
    group app(cloud)[アプリケーション]
    service web(server)[Webサーバー] in app
    service db(database)[データベース] in app
    web:R --> L:db
```

### ブロック図（block）

システムや機能をブロックとして配置し、全体の構造を表します。通常のフローチャートよりも、部品の配置を説明したい場合に向いています。

```mermaid
block-beta
    columns 3
    ユーザー space:2
    block:app
        画面 API
    end
    データベース
    ユーザー --> app
    app --> データベース
```

### C4図（C4Context）

ソフトウェアシステムを、利用者、システム、コンテナなどの階層で説明します。大きなシステムの構成を段階的に整理するのに便利です。

```mermaid
C4Context
    title オンラインショップのシステムコンテキスト
    Person(customer, "顧客", "商品を購入する人")
    System(shop, "オンラインショップ", "商品を販売するシステム")
    System_Ext(payment, "決済サービス", "外部決済サービス")
    Rel(customer, shop, "商品を購入する")
    Rel(shop, payment, "決済を依頼する")
```

### ユースケース図（usecaseDiagram）

利用者（アクター）が、システムで何をできるかを表します。要件整理の初期段階で使います。

```mermaid
usecaseDiagram
    actor User as ユーザー
    actor Admin as 管理者
    rectangle ショップ {
        (商品を検索する) as Search
        (商品を購入する) as Buy
        (商品を登録する) as Register
    }
    User --> Search
    User --> Buy
    Admin --> Register
```

### 要求図（requirementDiagram）

システムへの要求と、設計・実装・テストとの関係を表します。要求を追跡したい場合に役立ちます。

```mermaid
requirementDiagram
    requirement login {
        id: 1
        text: ユーザーはログインできる
        risk: medium
        verifMethod: test
    }
    element loginTest {
        type: test
        docRef: ログインテスト
    }
    login - verifies -> loginTest
```

## 5. 特殊な構造を表す図

### パケット図（packet）

ネットワークパケットやバイナリデータのビット配置を表します。プロトコルの仕様を説明するときに使います。

```mermaid
packet-beta
    0-3: "バージョン"
    4-7: "種別"
    8-15: "長さ"
    16-31: "データ"
```

### ベン図（venn）

集合の共通部分や、重なりのない部分を表します。条件の比較や分類の説明に向いています。

```mermaid
venn-beta
    title 利用している機能
    A: [検索, 通知, お気に入り]
    B: [通知, お気に入り, 購入履歴]
```

### 魚骨図（ishikawa）

問題の原因を、人・方法・環境などのカテゴリに分けて整理します。原因分析や障害調査で使います。

```mermaid
ishikawa-beta
    title 障害の原因
    head[画面が表示されない]
    cause[ネットワーク]
    cause[サーバー]
    cause[ブラウザー]
```

### 鉄道図（block-beta / railroad）

鉄道図（Railroad Diagram）は、文法や入力規則を、分岐や順序を持つ線路のように表します。パーサーの文法を説明するときに使います。

```mermaid
railroad-beta
    start
    choice
        token
        sequence
            token
            token
        end
    end
    end
```

## 6. 目的に応じた選び方

| 説明したいこと | 図 |
| --- | --- |
| 出来事や計画を時系列で表す | タイムライン |
| タスクの状態を管理する | カンバン |
| 2つの軸で項目を分類する | クアドラント図 |
| 数値の流れを表す | サンキー図 |
| 数値の変化を比較する | XYチャート、レーダーチャート |
| 階層と量を同時に表す | ツリーマップ |
| サービスやシステムの構成を表す | アーキテクチャ図、ブロック図 |
| システムを利用者・コンテナ単位で整理する | C4図 |
| 利用者と機能の関係を表す | ユースケース図 |
| 要求とテストの関係を追跡する | 要求図 |
| データのビット配置を表す | パケット図 |
| 集合の重なりを表す | ベン図 |
| 問題の原因を分類する | 魚骨図 |
| 文法や入力規則を表す | 鉄道図 |

Mermaidには、ここで紹介した図以外にも実験的な図や新しく追加される図があります。図の種類を増やすことよりも、読み手が理解しやすい図を選び、必要な情報だけを載せることを優先しましょう。
