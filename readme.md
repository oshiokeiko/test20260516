# コードを一切書いていない状態からスタートする場合
- GitHub 上にプロダクト用のリモートリポジトリを作成する。
- 基本プロダクト・プロジェクト単位でリポジトリを作る.
- ssdになっていることを確認する。

### 作成したリポジトリをクローンする
git clone YOUR_REPOSITORY_URL
そのファイルをVS codeで開き、ファイルを作る

### 全てのファイルをステージングする
git add .

### 特定のファイル（例: index.html）をステージングする
git add index.html

### ステージングしたファイルをコミットする．
git commit -m "commit message"