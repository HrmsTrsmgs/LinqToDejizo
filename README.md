# LinqToDejizo

デ辞蔵の辞書検索と Amazon の旧商品検索を LINQ で記述する .NET 11 のクライアントです。両クライアントは `Marimo.ExpressionTreeParserCombinators` を使って式ツリーから検索条件を読み取り、それぞれの API の要求に変換します。

## Windowsで開発を始める

**`開発環境セットアップ/開発環境をセットアップ.cmd` をダブルクリックしてください。** PowerShell 7、VS Code、Git、GitHub CLI（`gh`）、ripgrepを用意します。.NET 11 SDKとローカルNuGetパッケージを用意し、ビルドとテスト一覧の取得を確認します。 [手動セットアップ](docs/development-environment.md)

デ辞蔵は2026年4月にサービスを終了しました。Amazon 側は旧 `AWSECommerceService` の XML 形式を扱います。Amazon が案内する現行の接続先は Creators API です。[デ辞蔵の提供終了案内](https://www.east-education.jp/supports/help/)・[Amazon の移行ガイド](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/migrating-to-creatorsapi-from-paapi)

## ビルド

.NET 11 SDK と [中核ライブラリ](https://github.com/HrmsTrsmgs/ExpressionTreeParserCombinators) のソースを使います。次の PowerShell の例では二つのリポジトリを同じ親ディレクトリに配置し、生成した NuGet パッケージをローカルで受け渡します。

```powershell
$feed = (New-Item -ItemType Directory -Force ../marimo-packages).FullName
dotnet build ../ExpressionTreeParserCombinators/ExpressionTreeParserCombinators.slnx -c Release "-p:PackageOutputPath=$feed"
dotnet restore LinqToDejizo.sln "-p:RestoreAdditionalProjectSources=$feed"
dotnet build LinqToDejizo.sln -c Release --no-restore "-p:PackageOutputPath=$feed"
```

既存のテストは外部サービスから返る辞書の件数・本文や書名を検証します。テスト一覧はサービスに接続せずに確認できます。

```sh
dotnet test --solution LinqToDejizo.sln -c Release --no-build --list-tests
```
