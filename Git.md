# Git関連の覚書き

### 基本
- origin/master: リモートリポジトリ「origin」のブランチ「master」を示す
- origin/HEAD: cloneした時にデフォルトでcheckoutされるブランチを示す（デフォルトはmaster）
- clone fork:サーバーサイドにおけるクローン


# よく使う
- git pull --rebase origin develop
- git fetch --prune ( git fetch -p ):削除されたリモートブランチをローカルに適用する
- git branch -vv:ブランチがリモートのどこをトラッキングしているか
- git branch
- git branch -al
- git push -u origin feature/xxxx
- git push [reponame] [branchname]:[branch]:reponameリポジトリのbranchに、ローカルブランチのbranchnameをプッシュ
- git push --delete origin branch_name
- git commit --amend --no-edit
- git checkout -b [branchname] [(reponame/) branch]
- git stash
- git stash list
- git stash pop
- git statsh clear
- git diff [branchnameA] [branchnameB]
- git diff --name-status  [branchnameA] [branchnameB] :簡易表示
- git push repo_name local_branch:other_remote_branch


# ユースケース毎
## クローン
### 〇クローンする時にチェックアウトするブランチを指定する
```git
git clone -b [branchname] [https://リポジトリのURL]
```

## ローカル
### 〇ローカルにブランチを作成して＆切り替え
```git
git checkout master       # masterブランチを選択（ベースブランチ）
git checkout -b develop   # -bでdevelopブランチをローカルに作成して切り替える
```

### 〇ローカルのブランチ名を変更する
```git
git branch -m [old-branch-name] [new-branch-name]
```

### 〇ローカルのブランチを削除する
```git
git branch --delete [branch-name] # HEAD にマージしたブランチを削除する
git branch -D [branch-name] # HEAD にマージしたかどうかを問わずにブランチを削除する
```

### 〇前回のコミットと合わせて再コミット
```git
git commit --amend
git commit --amend -m "overwite commit message" # -mで一行メッセージ更新
git commit --amend --no-edit # --no-editでコミットメッセージ修正しない（前回と同じ）
```

### 〇変更を破棄して強制的にブランチを切り替える
```git
git checkout -f [branchname]
```

### 〇全ての変更をなかったことにする（直前のコミット状態に戻す）
```git
git reset --hard HEAD
```

### 〇特定のファイルのみなかったことにする（直前のコミット状態に戻す）
```git
git checkout HEAD [filename]
```

### 〇ローカルブランチをリモートブランチで上書きする（ローカルブランチの状態が良く分からなくなった時など）
```git
$ git fetch origin
$ git reset --hard origin/develop # developには上書き元のリモートブランチを指定
```

### 〇developの変更内容を取り込む（マージ）
```git
// developをtarget-local-branchに取り込む
git fetch origin/develop           # developを最新化
git checkout [target-local-branch] #
git merge origin/develop           # developの変更内容をtarget-local-branchにマージ
```

### 〇developの変更内容を取り込む（リベース）
```git
// developをfetchして最新化後に、origin/developをベースにリベース
git checkout [target-local-branch] #
git pull --rebase origin develop   # fetch & rebase 
```

### 〇git mergeする前にコンフリクトを確認する（dry-run）
```git
# developにfeature-xxxをマージする前にコンフリクト有無を調べる
git checkout devleop               # developに切り替え
git merge feature-xxx --no-commit  # マージしてステージングを行うが、コミットはしない
git status                         # 変更内容を確認できる
git merge --abort                  # マージを取り消し、マージ前の状態に戻す
```

### 〇パッチの作成（format-patch）
```git
# feature-xxxをdevelopに取り込む場合の例
git checkout feature-xxx
git format-patch develop --stdout > feature-xxx.patch
```

### 〇パッチの適用（format-patch）
```git
# feature-xxxをdevelopに取り込む場合の例
git checkout develop
git apply feature-xxx.patch --check # --checkでコンフリクトの有無を事前に確認できる
git apply feature-xxx.patch
```

### 〇パッチの作成＆適用（diff）
```git
// target-fileの差分（ステージング前の修正等）
git diff target-file > xxxx.patch  # ブランチ等のdiff結果でも良い
patch --dry-run -p1 < xxxx.patch   # 実行結果を確認 p1はディレクト階層指定らしい
patch -p1 < xxxx.patch             # パッチを適用
```

### 〇コミットをまとめる(git rebase -i)
```git
# 1. gitのログを確認してまとめる対象のコミットを確認
git log --graph --oneline
# 2. rebaseを開始
git rebase -i HEAD~3 # 例では3つ前までを対象にrebase
# 3. viが起動して、コミットを編集する画面になるので、編集（大体はsquashで良い）して wq で保存する（コミットされる）
# ※コメントを空にするとrebaseをキャンセルできる
# 4. gitのログを確認
git log --graph --oneline
# 5. 必要なら既存のリモートブランチを更新（コミットハッシュが変わるのでforce指定が必要）
git push -f [branch]
```
#### 良く使うオプション
- squash(s): commit内容を一つ前のcommitに統合、コメントの編集ができて、編集後に統合される
- fixup(f): commit内容を一つ前のcommitに統合、コメントの編集できずに統合される
- reword(r): commitはそのまま残る、コメントを編集できる

### 〇過去のコミットメッセージを変更
git rebase -i で 対象コミットに対してrewordを指定する


## リモート
### 〇ローカルブランチとリモートブランチの紐付け設定
```git
git branch (ローカルブランチ名) -u origin/(リモートブランチ名)
```

### 〇リモートリポジトリの変更を全て取得（ローカルのリモートトラッキングブランチに反映）
```git
git fetch [リモートリポジトリ名 デフォルトはorigin] --all
```

### 〇リモートリポジトリのブランチをベースにローカルのブランチ作成して切り替える
```git
git checkout -b [local-branch-name] [repo-name/branch]
```

### 〇リモートトラッキングブランチを指定してpush
```git
// upstreamを指定する
git push -u origin develop # -uでorigin/developの紐づけ（リモートトラッキングの設定）
```

### 〇リモートリポジトリの追加と削除（複数のリポジトリを使う時）
```git
git remote add [rpo-name] [URL] # 追加 githubの例 git@github.com:your-account/repository-name.git
git remote                      # 確認
git remote rm [repo-name]       # 削除
```

### 〇リモートリポジトリを指定してpush
```git
// other-remote-branchが存在すれば更新、なければ新規作成
git push [repo-name] [local-branch]:[other-remote-branch] # ":" を忘れないように注意
```

### 〇リモートリポジトリの内容をローカルに強制上書きする
```git
git fetch origin develop        # リモートの最新を取得
git reset --hard origin/develop # 強制的にリセット
```

## エクスポート
### 〇任意のブランチをgit管理のファイルだけアーカイブする
```git
git checkout [任意のブランチ]
git archive HEAD -o [ファイル名.zip] # zip or tar
```

## 差分表示（git diff/git difftool）
### 〇ワーキングツリーとインデックス（add～commit前）の差分を表示
*git add後に修正した内容を確認する時など*
```git
git diff
git difftool -d
                   比較
                +----------+
HEAD^ - HEAD - INDEX - WorkingTree
```

### 〇HEAD とインデックスの差分を表示
*git commit前の内容を確認する時など*
```git
git diff --cachecd
git difftool -d --cachecd
            比較
         +-------+
HEAD^ - HEAD - INDEX - WorkingTree
```

### 〇HEAD とワーキングツリーの差分を表示
*前回コミットからの差分を確認する時など*
```git
git diff HEAD
git difftool -d HEAD
                比較
         +----------------+
HEAD^ - HEAD - INDEX - WorkingTree
```

### 〇コミット間、ブランチ間の差分を表示。
```git
git diff HEAD^..HEAD
git difftool -d HEAD^..HEAD
     比較
  +------+
HEAD^ - HEAD - INDEX - WorkingTree
```

## マージについて
### 〇--no-ffでmergeしよう
以下のメリットがあるので、メインブランチ（master/develop）へマージする際は、fast-forword できる場合でも、mergeコミットを作成する方が良い。

- mergeコミットのdiffを見るだけでそのブランチで行われた作業を見ることができる
- mergeコミットを取り消すことでmerge作業自体をなかったことにできる
- サポートブランチをメインブランチにマージしたことがわかりやすい（treeで見やすい）

```git
$ git merge --no-ff topic
```


## ログの確認
### 〇コミットログをグラフィックに表示 
```
git log --graph
```


# Git管理対象外にする方法

## 〇チームで設定を共有して良い場合（共通的な設定）
.gitignoreに記載すれば良さそう。

## 〇個別の設定

.git/info/excludeに無視したいファイルを追記する

```
# git ls-files --others --exclude-from=.git/info/exclude
# Lines that start with '#' are comments.
# For a project mostly in C, the following would be a good set of
# exclude patterns (uncomment them if you want to use them):
# *.[oa]
# *~
ignored-file.txt
```

# Gitの設定ファイル（gitconfig）
設定ファイルにはlocal、global、systemがある。  
local > global > systemで優先される。


## 場所
### 〇local
対象リポジトリ内の `.git/config`

### 〇global
ログインユーザのHOMEディレクトリ配下の .gitconfig  
つまり、`C:¥Users¥[user]¥.gitconfig`

### 〇system
git for windowsの場合、以下。  
`C:¥Program Files¥Git¥mingw64¥etc¥gitconfig`



# 参考サイト

https://git-scm.com/book/ja/v2/Git-%E3%81%AE%E3%81%95%E3%81%BE%E3%81%96%E3%81%BE%E3%81%AA%E3%83%84%E3%83%BC%E3%83%AB-%E3%83%AA%E3%82%BB%E3%83%83%E3%83%88%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E8%AA%AC#_%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%82%A2%E3%82%A6%E3%83%88%E3%81%A8%E3%81%AE%E9%81%95%E3%81%84

http://kray.jp/blog/git-pull-rebase/

https://qiita.com/yanutetsu/items/bdafe41594327a422b00

https://gist.github.com/yatemmma/6486028

https://qiita.com/mather314/items/a1536c52a2eb0426b2b5

https://qiita.com/muran001/items/dea2bbbaea1260098051
