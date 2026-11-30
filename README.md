# 綴録 -TEIROKU-

綴録 -TEIROKU- は、創作本文とキャラクターや国名、その他自分で作った設定などの資料を連携して管理する、Windows/Linux向けデスクトップ執筆ソフトです。

## リリース

現在のバージョンは **1.0.0** です

| OS | 配布形式 | ダウンロード | 実行条件 |
|---|---|---|---|
| Windows x64 | 軽量版 | [ZIP](artifacts/1.0.0/Teiroku-1.0.0-win-x64-lite.zip) | .NET 9 Runtime (x64) |
| Linux x64 | 軽量版 | [tar.gz](artifacts/1.0.0/Teiroku-1.0.0-linux-x64-lite.tar.gz) | .NET 9 Runtimeとデスクトップ環境 |
| Windows x64 | 自己完結版 | [ZIP](artifacts/1.0.0/Teiroku-1.0.0-win-x64.zip) | .NET Runtime同梱 |
| Linux x64 | 自己完結版 | [tar.gz](artifacts/1.0.0/Teiroku-1.0.0-linux-x64.tar.gz) | .NET Runtime同梱、デスクトップ環境 |

配布ファイルのSHA-256は [`artifacts/1.0.0/SHA256SUMS.txt`](artifacts/1.0.0/SHA256SUMS.txt) で確認できます。

## 主な機能

- 作品ごとの複数のUTF-8本文ファイルを管理
- キャラクター、カントリー、ユーザー定義カテゴリーの設定資料
- 作品本文内の設定名・別名を色付き表示し、クリックして右ペインに設定内容を表示
- 設定テンプレートの編集、テーマ切替、外部テキストファイルとの連携
- Ctrl+S保存、本文を開いたときは同じアプリウィンドウ内で画面を切替

## 動作環境

- Windows x64 または Linux x64
- ソースからビルドする場合: .NET 9 SDK
- 軽量版を利用する場合: .NET 9 Runtime

## ビルド

リポジトリのルートで実行します。

```sh
dotnet restore src/SousakuEditer.App/SousakuEditer.App.csproj
dotnet build src/SousakuEditer.App/SousakuEditer.App.csproj -c Release
```

軽量版の発行例:

```sh
dotnet publish src/SousakuEditer.App/SousakuEditer.App.csproj \
  -c Release -r linux-x64 --self-contained false \
  -p:DebugType=None -p:DebugSymbols=false \
  -o artifacts/1.0.0/linux-x64-lite

dotnet publish src/SousakuEditer.App/SousakuEditer.App.csproj \
  -c Release -r win-x64 --self-contained false \
  -p:DebugType=None -p:DebugSymbols=false \
  -o artifacts/1.0.0/win-x64-lite
```

## データとライセンス

ユーザーデータはアプリ本体と分離して、ユーザーのDocumentsフォルダー配下に保存します。本文・設定資料はUTF-8テキスト形式です。

このリポジトリのライセンスは未設定です。再配布・改変の条件は、公開前にプロジェクトの方針に合わせて設定してください。
