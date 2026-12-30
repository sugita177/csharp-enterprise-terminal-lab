# C# (.NET 10) Enterprise Terminal Lab

エンタープライズ向け携帯端末（ハンディターミナル等）のコア設計・オフライン耐性・I/O 抽象化を題材に、モダン C# の文法と設計イディオムを学ぶための UI なし学習ラボです。

## 開発環境（Docker / OrbStack）

```bash
# コンテナ起動
docker compose up -d

# テスト実行
docker compose exec dotnet dotnet test

# パッケージ追加例
docker compose exec dotnet dotnet add src/TerminalCore package <PackageName>
```

## ディレクトリ構成

- `src/TerminalCore`: コアライブラリ
- `tests/TerminalCore.Tests`: xUnit テストプロジェクト
- `docs/`: 各フェーズの学習ノート
