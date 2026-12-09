# CS146S: The Modern Software Developer 課題リポジトリ

このリポジトリは、2026年秋学期にスタンフォード大学で開講される [CS146S: The Modern Software Developer](https://themodernsoftware.dev) の課題をまとめたものです。

## リポジトリのセットアップ
以下の手順は Python 3.12 で動作します。

1. Anaconda をインストールする
   - ダウンロードしてインストール: [Anaconda Individual Edition](https://www.anaconda.com/download)
   - `conda` が `PATH` に通るよう、新しいターミナルを開きます。

2. Conda 環境(Python 3.12)を作成して有効化する
   ```bash
   conda create -n cs146s python=3.12 -y
   conda activate cs146s
   ```

3. Poetry をインストールする
   ```bash
   curl -sSL https://install.python-poetry.org | python -
   ```

4. Poetry でプロジェクトの依存関係をインストールする(有効化した Conda 環境の中で実行)
   リポジトリのルートで:
   ```bash
   poetry install --no-interaction
   ```
