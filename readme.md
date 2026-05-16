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

### 現在操作している branchを確認する
git branch

### まずは develop branch を作成する．下記のコマンドを実行する
git branch develop

### branch を切り替える
git switch develop
アスタリスクの表示がある方が、今いる枝
枝を移動したい時は git switch 移動したいブランチ名