# PolyglotNotebooksDemo

Polyglot Notebooksの代わりを考えるために作成したリポジトリです。

## Overview

Polyglot Notebooksを使わずに、Jupyter Notebook上でC#を動かす方法を試しています。Pythonカーネルの上でIPythonのセルマジックを定義し、セルに書いたC#のコードをそのまま`dotnet run`に渡して実行するという仕組みです。.NET SDKのファイルベースアプリ実行を使うため、プロジェクトファイルを用意せずにC#のコードだけで動かせます。

## 仕組み

`register_cell_magic`で`%%csharp`というセルマジックを登録します。セルの中身をC#のソースコードとして`dotnet run`に渡し、標準出力をノートブックに表示します。

セルマジックに引数として変数名を渡すと、C#側の標準出力をその名前でPythonの変数に格納します。C#で処理した結果をJSONで出力し、Python側で`json.loads`して受け取るといった使い方ができます。

## サンプル

`sample`ディレクトリに置いてあるサンプルは以下のとおり

- `Hello/Program.cs` ファイルベースアプリとして`dotnet run`で直接実行できる最小のC#コード
- `LikeNotebook/Program.ipynb` セルの内容を一時ファイルに書き出してから`dotnet run --file`で実行する例
- `ShareCells/Program.ipynb` セルの内容を標準入力で`dotnet run -`に渡し、実行結果をPythonの変数として受け取る例

`ShareCells`では`%%csharp response`のように変数名を指定すると、次のセルで`print(response)`として参照できます。C#側で`System.Text.Json`を使ってJSONを出力し、Python側で辞書として読み取るセルも含めています。

## 動作環境

Dev Containerの構成は`.devcontainer/devcontainer.json`に記述しています。コンテナには.NET 10のSDKが入り、VS Codeの拡張機能としてC# Dev Kit、Jupyter、Pythonが有効になります。

ノートブックはPythonの仮想環境をカーネルとして実行します。リポジトリ直下に`.venv`を作成し、`ipykernel`をインストールした上でVS Codeからカーネルとして選択してください。`.venv`は`.gitignore`で除外しています。

## 使い方

1. Dev Containerでリポジトリを開く
2. Pythonの仮想環境を作成してJupyterのカーネルとして選択する
3. `sample/LikeNotebook/Program.ipynb`または`sample/ShareCells/Program.ipynb`を開き、先頭のセルから順番に実行する

`sample/Hello/Program.cs`はノートブックを使わずに次のコマンドで実行できます。

```sh
dotnet run sample/Hello/Program.cs
```

## ライセンス

`LICENSE`を参照してください。
