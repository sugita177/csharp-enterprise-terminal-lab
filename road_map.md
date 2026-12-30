# C# (.NET 10) Enterprise Terminal Lab — 学習ロードマップ

エンタープライズ向け携帯端末（ハンディターミナル等）のコア設計・オフライン耐性・I/O 抽象化を題材に、モダン C# の文法と設計イディオムを段階的に習得するためのロードマップです。

---

## Phase 0（前半）: C# の基礎文法と不変モデリング
- **扱う文法・機能**:
  - Properties（`get; init;`、`required`）
  - `record` 型 / Primary Constructor
  - Nullable 参照型（`string?`）
  - Pattern Matching（`switch` 式、`is` 演算子、プロパティパターン）
- **題材**: スキャン結果（バーコード文字列・種別・タイムスタンプ等）や送信 DTO の不変（Immutable）な値オブジェクト設計。
- **チェックリスト**:
  - [ ] `ScanResult` などの不変値オブジェクト設計・実装
  - [ ] Pattern Matching によるバーコード種別判定・バリデーション

## Phase 0（後半）: xUnit 入門（Phase 1 の前に独立して実施）
- **扱う文法・機能**:
  - `[Fact]` と `[Theory]` + `[InlineData(...)]`
  - `Assert.Equal`、`Assert.True`、`Assert.Throws<T>`
  - コンストラクタと `IDisposable.Dispose()` によるテスト分離・ライフサイクル
  - AAA パターン（Arrange / Act / Assert）
- **完了条件**:
  - [ ] `[Fact]` と `[Theory]` のテストを書き `dotnet test` をパスする
  - [ ] `docs/` に PHPUnit との比較メモを作成する

## Phase 1: `IBarcodeScanner` の抽象化と DI / イベント制御（TDD 開始）
> ここから **テストファースト（Red → Green → Refactor）** で進める。
- **扱う文法・機能**:
  - `interface`、コンストラクタインジェクション（DI）
  - `Action` / `Func`、`event`、ラムダ式
  - 拡張メソッド（`this` 引数）
- **題材**: ハードウェア I/O のモック化、連続スキャン時のチャタリング（重複入力）対策、読み取りエラーのシミュレーション。
- **完了条件**:
  - [ ] `IBarcodeScanner` と関連サービスのテスト・実装完了
  - [ ] `docs/` に学習ノートを作成

## Phase 2: LINQ と SQLite を用いたオフラインキュー
- **扱う文法・機能**:
  - `using` 宣言（`IDisposable`）
  - LINQ（`Select`、`Where`、`GroupBy` 等）
  - `try-catch-when` 例外フィルタ、カスタム例外
- **題材**: 電波断絶を想定した SQLite への一時保存（`Microsoft.Data.Sqlite` 等）、未送信キューの抽出・集計、特定エラー時のみリトライさせる制御。
- **完了条件**:
  - [ ] オフラインキューの永続化・抽出・例外制御のテスト・実装完了
  - [ ] `docs/` に学習ノートを作成

## Phase 3: 冪等性キーと指数バックオフによる API 同期
- **扱う文法・機能**:
  - `async` / `await`、`Task`、`CancellationToken`
  - xUnit の非同期テスト（`public async Task ...()`）
- **題材**: 通信タイムアウト・画面遷移時の処理中断、冪等性キー（Idempotency Key）による二重送信防止、指数バックオフ付きリトライ制御。
- **完了条件**:
  - [ ] 非同期同期エンジンとリトライ・キャンセル制御のテスト・実装完了
  - [ ] `docs/` に学習ノートを作成

## Phase 4: 非同期ストリームと高速パース（発展）
- **扱う文法・機能**:
  - `IAsyncEnumerable<T>`
  - `System.Threading.Channels`
  - `Span<T>` / `ReadOnlySpan<T>`
- **題材**: 連続スキャンイベントの非同期パイプライン処理、固定長電文やバーコード文字列の低アロケーションパース。
- **完了条件**:
  - [ ] 非同期パイプラインと低アロケーションパースのテスト・実装完了
  - [ ] `docs/` に学習ノートを作成
