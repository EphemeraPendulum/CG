# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## このディレクトリについて

コンピューターグラフィックス（CG）の実験・学習用ワークスペース。
物体の回転シミュレーションなど、視覚的な出力を作ることが目的。

## 出力形式の方針

- **HTML（推奨）**：`file://` で直接開けるシンプルな単一ファイル構成を優先する
- **Python デスクトップアプリ**：tkinter または pygame を使う場合
- 形式選択の基準：「他者に渡しやすいか」を重視する（exe 配布 or ブラウザで開くだけ）

## HTML/JavaScript CG の注意事項

- 単一 HTML ファイルに CSS・JS をインラインで書く（外部依存なし）
- Canvas 2D API または WebGL を使う（ライブラリなし or CDN 経由）
- `file://` で動作すること（Live Server 不要）

## Python CG の注意事項

- 実行：`python <スクリプト名>.py`
- 仮想環境が必要な場合は親ディレクトリの pipenv を使う：`cd .. && pipenv run python CG/<スクリプト名>.py`
- ファイル読み書きがある場合は `encoding='utf-8'` を明示する

## ファイル命名規則

- 内容がわかる名前をつける（例：`cube_rotation.html`、`2d_pendulum.py`）
- 実験的なバリエーションは末尾に番号またはラベルを付ける（例：`cube_rotation_v2.html`）

## 依頼の起点

`指示書.md` に今回の依頼内容が書かれている。作業前に必ず読む。
