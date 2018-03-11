# Git関連の覚書き

origin/master
リモートリポジトリ「origin」のブランチ「master」の位置を表しています。
origin/HEAD
リモートリポジトリ「origin」をクローンした時にダウンロードされるコミットの位置を表しています。
通常「origin/master」と同じ位置を指します。
master
ローカルリポジトリのブランチ「master」の位置を表しています。



競合した時にコミット履歴はどうなる？

プッシュした時はコミット履歴全て？

ローカルでは差分管理だっけ？

クローンはリポジトリ指定？全てのブランチがダウンロードされる？

HEAD

FETCH HEAD

STASHするときの順番（stash ⇒ check outかな？）


    fast-forward marge ：競合ない場合、ブランチ残らない
non-fast-forward marge ：競合ある場合、ブランチ残る


marge   AをBにマージ（合流）
rebase  AをベースにしていたBをCをベースにする（Cを取り込む）


checkoutはブランチの切り替え
切り替える時に差分をキャッシュするのがスタッシュ


git reset --hard HEAD~ コミット消す

pushする時の条件


・コミットをまとめる二つの方法
rebase -i：同一ブランチ上でコミットをまとめる
squash   ：マージするときにコミットをひとつに纏める

ローカルでは、commit --amendを常に使ってると楽かも


revertは直前のコミットを打ち消すコミットの時に便利かな


clone fork（サーバーサイドにおけるクローン）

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
### 〇クロースする時にブランチを指定する
```git
git clone -b [branchname] [https://リポジトリのアドレス]
```
### 〇ブランチを作成（ローカルに）＆切り替え＆リモートにPush
```git
// 1)ローカルにdevelop branch作成して切り替え
git checkout -b develop
// 2)develop branchをpushして、origin/developの紐づけ（リモートトラッキングの設定）
git push -u origin develop
```
### 〇リモートリポジトリの内容をローカルに強制上書きする
```git
// 1) リモートの最新を取ってきておいて・・
git fetch origin master

// 2) ローカルのmasterを、リモート追跡のmasterに強制的に合わせる！
git reset --hard origin/master
```
### 〇リモートリポジトリのブランチをチェックアウト後、ローカルのブランチも切り替える
```
git checkout -b [branchname] [(reponame/) branch]
```

### 〇変更を破棄して強制的にブランチを切り替える
```
git checkout -f [branchname]
```

### 〇リモートリポジトリの変更を全て取得（ローカルのリモートトラッキングブランチに反映）
```
git fetch --all
```

### 〇全ての変更をなかったことにする（直前のコミット状態に戻す）

```
git reset --hard HEAD
```

### 〇特定のファイルのみなかったことにする（直前のコミット状態に戻す）

```
git checkout HEAD [filename]
```

### 〇git mergeする前にコンフリクトを確認する（dry-run）
```
実際にマージを、安全に、行ってみることでコンフリクト発生を調べる。
git merge --no-commit <branch>: 現在のブランチに指定ブランチをマージしステージングを行うが、コミットはしない。
git merge --abort: マージを取り消し、マージ前の状態にステージングと作業ディレクトリを戻す。
```

# Git管理対象外にする方法

## .gitignore自身

.git/info/excludeに無視したいファイルを追記する。

```
# git ls-files --others --exclude-from=.git/info/exclude
# Lines that start with '#' are comments.
# For a project mostly in C, the following would be a good set of
# exclude patterns (uncomment them if you want to use them):
# *.[oa]
# *~
.gitignore
```

## .gitignore以外のファイル

.gitignoreに記載すれば良いでしょう。

# 参考サイト

https://git-scm.com/book/ja/v2/Git-%E3%81%AE%E3%81%95%E3%81%BE%E3%81%96%E3%81%BE%E3%81%AA%E3%83%84%E3%83%BC%E3%83%AB-%E3%83%AA%E3%82%BB%E3%83%83%E3%83%88%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E8%AA%AC#_%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%82%A2%E3%82%A6%E3%83%88%E3%81%A8%E3%81%AE%E9%81%95%E3%81%84

http://kray.jp/blog/git-pull-rebase/

https://qiita.com/yanutetsu/items/bdafe41594327a422b00

https://gist.github.com/yatemmma/6486028

https://qiita.com/mather314/items/a1536c52a2eb0426b2b5

https://qiita.com/muran001/items/dea2bbbaea1260098051