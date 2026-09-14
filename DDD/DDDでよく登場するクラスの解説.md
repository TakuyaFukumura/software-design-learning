# DDDでよく登場するクラスの解説

## 1. この資料の目的

DDD（ドメイン駆動設計）では、業務の考え方をいくつかのクラスやインターフェースに分けて表現します。
ただし、名前だけを見ると「EntityとAggregateは何が違うのか」「Serviceはどこまで書いてよいのか」と迷いやすいものです。

この資料では、ネットショップの**注文**を例に、DDDでよく登場するクラスを次の観点で整理します。

- 何を表すクラスなのか
- どのようなルールを持つのか
- どのクラスから使うのか
- 似たクラスとどう使い分けるのか

DDDのクラスは、最初からすべて作る必要はありません。
業務上のルールが現れたときに、そのルールを最も自然に表現できる場所へ責任を置くことが大切です。

## 2. 全体像

注文を確定するユースケースでは、次のようなクラスが登場します。

```mermaid
flowchart TD
    Controller[Controller<br/>HTTPの入出力]
    UseCase[Application Service / Use Case<br/>処理の流れ]
    Order[Order<br/>Aggregate Root / Entity]
    Money[Money<br/>Value Object]
    Repository[OrderRepository<br/>Repositoryのインターフェース]
    RepoImpl[JpaOrderRepository<br/>Repository実装]
    Event[OrderConfirmed<br/>Domain Event]
    Handler[Event Handler<br/>後続処理]
    DB[(Database)]

    Controller --> UseCase
    UseCase --> Repository
    UseCase --> Order
    Order --> Money
    UseCase --> Event
    RepoImpl -.implements.-> Repository
    RepoImpl --> DB
    Event --> Handler
```

この図では、中心に近いほど業務ルールを表し、外側ほど画面やデータベースなどの具体的な仕組みを担当します。

## 3. ドメイン層で使うクラス

### 3.1 エンティティ（Entity）

エンティティは、属性の値ではなく**識別子（ID）によって同一性を判断するオブジェクト**です。
注文番号が同じなら、注文金額や状態が変わっても同じ注文です。

エンティティには、状態だけでなく、その状態を正しく変更する操作も持たせます。

```java
public class Order {
    private final OrderId id;
    private OrderStatus status;

    public Order(OrderId id) {
        this.id = id;
        this.status = OrderStatus.DRAFT;
    }

    public void confirm() {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("作成中の注文だけ確定できます");
        }
        status = OrderStatus.CONFIRMED;
    }

    public OrderId id() {
        return id;
    }
}
```

`Order`の利用者が直接`status`を書き換えられないようにすると、「確定済みなのに再度確定する」といった不正な状態を防げます。

**使う場面**

- IDを持ち、時間の経過や操作によって状態が変わるもの
- 状態変更に業務ルールがあるもの

**注意点**

- getterとsetterだけのデータ入れにしない
- IDを持つだけで、必ずエンティティになるわけではない
- 外部から自由に状態を書き換えられないようにする

### 3.2 値オブジェクト（Value Object）

値オブジェクトは、**値そのものが同じかどうかで比較するオブジェクト**です。
金額、メールアドレス、住所、期間、商品コードなどを表すのに向いています。

値オブジェクトにすると、文字列や数値に埋もれていた制約を、その型の中へ集められます。

```java
public record OrderId(String value) {
    public OrderId {
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException("注文IDは必須です");
        }
    }
}

public record Money(int amount, String currency) {
    public Money {
        if (amount < 0) {
            throw new IllegalArgumentException("金額は0以上でなければなりません");
        }
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("通貨は必須です");
        }
    }

    public Money add(Money other) {
        if (!currency.equals(other.currency())) {
            throw new IllegalArgumentException("異なる通貨は加算できません");
        }
        return new Money(amount + other.amount(), currency);
    }
}
```

`String orderId`や`int amount`をどこでも使うのではなく、`OrderId`や`Money`を使うことで、型だけからも意味が伝わります。

**使う場面**

- 値に書式や範囲などのルールがあるもの
- 同じ単位や意味の値を、誤って混ぜたくないもの
- 値に関する計算や変換があるもの

**特徴**

- 通常は不変（作成後に内部の値を変更しない）
- IDによる同一性を持たない
- 不正な値を作れないよう、生成時に検証する

### 3.3 集約と集約ルート（Aggregate / Aggregate Root）

集約は、**一緒に整合性を守るオブジェクトのまとまり**です。
その外部公開窓口となるオブジェクトが集約ルートです。

注文集約では、`Order`が集約ルート、`OrderLine`が集約内部のオブジェクトになります。

```mermaid
classDiagram
    class Order {
        <<Aggregate Root>>
        -OrderId id
        -List~OrderLine~ lines
        +addLine(ProductId, Quantity, Money)
        +confirm()
    }
    class OrderLine {
        -ProductId productId
        -Quantity quantity
        -Money unitPrice
    }
    class Money {
        <<Value Object>>
        +add(Money)
    }
    Order "1" *-- "1..*" OrderLine
    OrderLine --> Money
```

`OrderLine`を外部から直接変更させず、`Order.addLine()`を通して操作します。
そうすると、「確定後は明細を追加できない」「数量は1以上」といったルールを`Order`と`OrderLine`で守れます。

**使う場面**

- 複数のオブジェクトを、1つの業務ルールの単位で更新する場合
- トランザクション内で、一緒に整合性を守る必要がある場合

**設計のポイント**

- 集約の外から内部オブジェクトを直接更新しない
- 他の集約を直接フィールドとして大量に持たない
- 1回の変更で必ず守るべきルールを基準に、大きさを決める

### 3.4 ドメインサービス（Domain Service）

ドメインサービスは、**特定の1つのエンティティに置くと不自然な業務ルール**を表します。
複数の集約や外部の知識を組み合わせる処理に向いています。

例えば、2つの口座をまたぐ送金は、送金元だけの責任とも送金先だけの責任とも言いにくいため、ドメインサービスにできます。

```java
public class TransferService {
    public void transfer(Account from, Account to, Money amount) {
        from.withdraw(amount);
        to.deposit(amount);
    }
}
```

**使う場面**

- 複数のエンティティや集約にまたがる業務ルール
- どのオブジェクトにも自然に所属しない、重要なドメイン操作

**使わない方がよい場面**

- 1つのエンティティの状態だけで判断できる処理
- データを取得して順番にメソッドを呼ぶだけの処理
- メール送信やSQLなど、業務ルールではなく外部処理を行う処理

まずエンティティや値オブジェクトに置けないかを考え、それでも不自然な場合にドメインサービスを使います。

### 3.5 ドメインイベント（Domain Event）

ドメインイベントは、**ドメインで重要な出来事が起きたこと**を表すオブジェクトです。
名前は「注文が確定された」のように、過去形で表すと意味が分かりやすくなります。

```java
public record OrderConfirmed(
    OrderId orderId,
    Instant occurredAt
) {}
```

注文確定後に在庫確保、メール送信、売上集計などを行う場合、`Order.confirm()`の中へすべて書くと注文のルールと外部処理が密結合になります。
`OrderConfirmed`を発行し、イベントハンドラーへ処理を分けると、注文集約の責任を小さく保てます。

```mermaid
flowchart LR
    Order[Order.confirm()]
    Order --> Event[OrderConfirmed]
    Event --> Stock[在庫確保]
    Event --> Mail[確認メール]
    Event --> Sales[売上集計]
```

イベントは「処理を必ずその場で完了させる命令」ではありません。
重複配信や再実行が起きても問題にならないよう、イベントハンドラーを設計する必要があります。

### 3.6 ファクトリ（Factory）

ファクトリは、**作成手順や生成条件が複雑なオブジェクトを作る責任**を持ちます。

単純なオブジェクトはコンストラクターで十分です。
一方、初期状態の組み立て、複数の値オブジェクトの生成、生成時の業務ルールなどが増えた場合はファクトリを検討します。

```java
public class OrderFactory {
    private final OrderIdGenerator idGenerator;

    public OrderFactory(OrderIdGenerator idGenerator) {
        this.idGenerator = idGenerator;
    }

    public Order create() {
        return new Order(idGenerator.next());
    }
}
```

**使い分け**

| 状況 | 選択 |
| --- | --- |
| 引数を渡すだけで作れる | コンストラクター |
| 生成手順が複雑 | ファクトリ |
| DBの行をドメインモデルへ復元する | リポジトリやMapperの復元処理 |

ファクトリに業務処理全般を集めるのではなく、「作る責任」に限定します。

## 4. アプリケーション層で使うクラス

### 4.1 アプリケーションサービス／ユースケース（Application Service / Use Case）

アプリケーションサービスは、**1つのユースケースを実行するための処理の順序を組み立てるクラス**です。

「注文を取得する」「ドメインモデルを操作する」「保存する」という流れは担当しますが、
「確定済みの注文は変更できない」といった業務ルール自体は`Order`へ委ねます。

```java
public class ConfirmOrderUseCase {
    private final OrderRepository orderRepository;

    public ConfirmOrderUseCase(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public void execute(OrderId orderId) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        order.confirm();
        orderRepository.save(order);
    }
}
```

**担当すること**

- 入力を受け取り、処理の順番を決める
- トランザクション境界を定める
- 必要な集約を取得して保存する
- 結果を画面やAPI向けの出力へ変換する

**担当しないこと**

- ドメインルールの重複実装
- SQLやHTTPクライアントの直接操作
- `Order`の内部状態を直接変更すること

### 4.2 リポジトリ（Repository）

リポジトリは、**集約を保存・取得するためのドメイン側の窓口**です。
ドメイン層ではインターフェースを定義し、データベースへの具体的な処理は外側で実装します。

```java
public interface OrderRepository {
    Optional<Order> findById(OrderId orderId);
    void save(Order order);
}
```

```mermaid
flowchart LR
    UseCase[ConfirmOrderUseCase] --> Port[OrderRepository<br/>インターフェース]
    Adapter[JpaOrderRepository<br/>実装] -.implements.-> Port
    Adapter --> DB[(Database)]
```

リポジトリは、すべてのテーブルに1つ作るものではありません。
基本的には、集約を単位に「その集約を再構成して保存する」ために作ります。

**よくある誤り**

- `findAll()`など、画面都合の検索をすべてドメインリポジトリへ追加する
- SQLの条件やORMの型をドメイン層へ漏らす
- 集約ではなく、テーブルのCRUDをそのまま公開する

画面表示用の複雑な検索は、別のQuery ServiceやRead Modelとして分ける方法もあります。

### 4.3 仕様（Specification）

仕様は、**業務上の条件を名前の付いたオブジェクトとして表すもの**です。
条件の組み合わせや再利用が必要なときに役立ちます。

```java
public interface Specification<T> {
    boolean isSatisfiedBy(T candidate);
}

public class EligibleForDiscount implements Specification<Customer> {
    @Override
    public boolean isSatisfiedBy(Customer customer) {
        return customer.purchaseCount() >= 10
            && !customer.isSuspended();
    }
}
```

単純な`if`を無理に仕様クラスへ変える必要はありません。
条件が複数箇所で使われる、組み合わせる、業務用語として会話に登場する、といった場合に検討します。

## 5. 外側の層で使うクラス

### 5.1 DTO（Data Transfer Object）

DTOは、**層やシステムの境界を越えてデータを運ぶためのオブジェクト**です。
HTTPリクエスト・レスポンス、メッセージ、外部APIの形式などを表します。

```java
public record ConfirmOrderRequest(String orderId) {}

public record OrderResponse(String orderId, String status) {
    public static OrderResponse from(Order order) {
        return new OrderResponse(
            order.id().value(),
            order.status().name()
        );
    }
}
```

DTOをそのままエンティティとして使うと、外部入力の都合やJSON形式がドメインモデルへ入り込みます。
入力DTOから値オブジェクトを作り、ユースケースへ渡す境界を作ると、責任が分かれます。

### 5.2 Controller

Controllerは、**HTTPや画面などの外部入力をユースケースへ変換し、結果を外部形式へ戻すクラス**です。

```java
public class OrderController {
    private final ConfirmOrderUseCase confirmOrderUseCase;

    public void confirm(ConfirmOrderRequest request) {
        confirmOrderUseCase.execute(new OrderId(request.orderId()));
    }
}
```

Controllerに業務ルールを書くと、別の入口（バッチ、別API、メッセージ処理）から同じルールを使えません。
Controllerは薄く保ち、業務の判断はドメイン層へ置きます。

### 5.3 Repository実装、Mapper、Gateway

`JpaOrderRepository`のようなRepository実装は、ドメインのインターフェースをデータベースへ接続します。
ORMのEntityとドメインのEntityが異なる場合は、Mapperを使って相互変換します。

```mermaid
flowchart LR
    DomainOrder[Domain Order]
    Mapper[OrderMapper]
    PersistenceOrder[Persistence Order<br/>ORM Entity]
    DB[(Database)]

    DomainOrder --> Mapper
    Mapper --> PersistenceOrder
    PersistenceOrder --> DB
    DB --> PersistenceOrder
    PersistenceOrder --> Mapper
    Mapper --> DomainOrder
```

外部決済、メール、在庫APIなどを呼ぶクラスはGatewayやClientと呼ばれることがあります。
これらは外部システムの失敗、タイムアウト、認証などを扱いますが、ドメインルールそのものは持たせません。

## 6. どのクラスに処理を書くか

迷ったときは、処理の内容から責任を決めます。

| 処理の内容 | 置き場所 |
| --- | --- |
| 値の形式や範囲を保証する | 値オブジェクト |
| 1つのものの状態を変更する | エンティティ |
| 集約内の整合性を守る | 集約ルート |
| 複数のドメインオブジェクトにまたがるルール | ドメインサービス |
| 業務上の出来事を通知する | ドメインイベント |
| 複雑な生成処理 | ファクトリ |
| 取得・変更・保存の順番を組み立てる | アプリケーションサービス |
| 集約を保存・再構成する | リポジトリ |
| HTTPやJSONへ変換する | Controller / DTO |
| SQL、ORM、外部APIを扱う | Infrastructureの実装 |

次の質問も役立ちます。

1. その処理は、業務ルールか、それとも外部技術の処理か
2. 1つのオブジェクトだけで判断できるか
3. その処理がないと、不正な状態を作れてしまうか
4. 同じルールを別の入口からも使うか
5. データベースやHTTPを知らない状態でテストできるべきか

## 7. 注文確定の処理をつなげて見る

```mermaid
sequenceDiagram
    actor User as 利用者
    participant Controller
    participant UseCase as ConfirmOrderUseCase
    participant Repo as OrderRepository
    participant Order as Order集約
    participant Event as Domain Event

    User->>Controller: 注文確定を依頼
    Controller->>UseCase: OrderIdを渡す
    UseCase->>Repo: 注文を取得
    Repo-->>UseCase: Order
    UseCase->>Order: confirm()
    Order->>Event: OrderConfirmedを記録
    UseCase->>Repo: 注文を保存
    UseCase-->>Controller: 成功結果
    Event-->>Event: 在庫・通知処理へ連携
    Controller-->>User: 注文を確定しました
```

この流れで、各クラスの責任は次のようになります。

- `Controller`：入力形式を変換し、ユースケースを呼ぶ
- `ConfirmOrderUseCase`：取得、実行、保存の順番を決める
- `Order`：注文を確定できるか判断し、自分の状態を変更する
- `OrderRepository`：注文の取得と保存を抽象化する
- `OrderConfirmed`：確定という出来事を後続処理へ伝える

## 8. クラスを増やしすぎないための注意

DDDでは多くのパターンが紹介されますが、すべてのクラスを最初から作る必要はありません。

- 値にルールがなければ、単純な型で十分な場合がある
- 生成が単純なら、ファクトリは不要
- 条件が1箇所だけなら、仕様クラスは不要
- 外部処理がなければ、ドメインイベントは不要な場合がある
- 小さな機能では、アプリケーションサービスが薄い関数でもよい

大切なのは、クラス名を増やすことではなく、**変更理由の異なる責任を分け、業務ルールを分かりやすい場所へ置くこと**です。

## 9. まとめ

DDDでよく登場するクラスは、次のように整理できます。

```text
Entity              = IDで同一性を判断し、状態を持つ
Value Object        = 値と、その値に関するルールを持つ
Aggregate Root      = 集約の外部公開窓口として整合性を守る
Domain Service      = 1つのオブジェクトに置きにくい業務ルールを持つ
Domain Event        = 業務上の重要な出来事を表す
Factory             = 複雑なオブジェクト生成を担当する
Application Service = ユースケースの処理順序を組み立てる
Repository          = 集約の保存・取得を抽象化する
DTO                 = 境界を越えてデータを運ぶ
Controller          = 外部入力をユースケースへつなぐ
```

最初に考えるべきなのは「どのパターンを使うか」ではありません。
**業務上のルールは何か、そのルールをどのオブジェクトが守るのが自然か**を考えることが、DDDのクラス設計の出発点です。
