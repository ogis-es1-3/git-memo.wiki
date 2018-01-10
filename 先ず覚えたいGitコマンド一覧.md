## 先ず一覧

|コマンド|説明|影響する環境|
| :- | :- | :-: |
| `git clone http***.git` | **初期設定**に使う。次の作業を裏で行う<br>・ソースをローカルへ取得<br>・ローカルGitリポジトリの作成<br>・`origin`という名でリモートと関連付ける | リモート⇒ローカル|
| `git pull <remote> <branch>` | `remote`の`branch`からソース**差分を取得**する。<br>その後、ローカルソースとmergeまで行う。<br>　(オプションでrebaseに変更可) | リモート⇒ローカル |
| `git push <remote> <branch>` | `remote`の`branch`へ**ソースを上げる**。<br>差分を追随してから行うとGood | ローカル⇒リモート |
| `git remote` | リモートとの通信のための**エイリアスを確認** | ローカル |
| `git remote add http***.git` | リモートとの通信のための**エイリアスを追加** | ローカル |
| `git add` | Git上に**ファイルを追加** | ローカル |
| `git rm --cache` | Git上から**ファイルを削除**。<br>**注：オプション無し`git rm <ファイル名>`は物理削除してしまう** | ローカル |
| `git commit` | ファイルをローカルリポジトリへコミット<br>`-m`のコミットメッセージは必須 | ローカル |
| `git checkout` | **ブランチ**を変更。<br>`-b`オプションで新規ブランチ作成 | ローカル |
| `git merge <branch1> <branch2>` | `branch1`から`branch2`へ**マージ**を行う。<br>新しく「マージ」というコミット履歴を作ってソースを合わせる。 | ローカル |
| `git rebase <branch1> <branch2>` | `branch1`から`branch2`へ**リベース**を行う<br> `branch1`と`branch2‘のコミット履歴を順番に追い直すことでソースを合わせる。| ローカル |
| `git stash` | 更新したけど、まだコミットしたくない**ソースを一時退避** | ローカル |

コマンドの種類や使い方は他にも多数存在するが、ここに書ききれないので気になれば聞いておくれ。  
私も全ては分かりません。



### リモートとの操作
* `git remote`  
今後、リモートとの通信をするためにエイリアスを付けましょうね。といった感じ。  
pull や push をする時に、どこのリポジトリを参照させますか、というのを事前に定めるために利用する。  
ちなみに野村は個人リポジトリはを「origin」、組織リポジトリを「super」と名付けています。
* `git pull`  
開発する時は一方通行の法則から組織リポジトリからのみ実行する。  


##### 初期設定から開発までのコマンドの流れ
```
$ git clone http*****SampleApp.git　　←先ずプロジェクトをクローン（初期設定）する
$ cd SampleApp　　　　　　　　　　←プロジェクトフォルダに移動
(master)$ git remote　　　　　　　　←リモートの設定を確認。デフォルトはoriginだけ存在。
origin

(master)$ git remote add super http:***SampleApp.git　　　←組織リポジトリをsuperという名で関連付け。
(master)$ git remote 　　　　　　　　←リモートを確認すると、superも追加されている
origin
super

(master)$ git checkout -b develop　　　←masterで作業するのもあれなんで適当なブランチを切る
(develop)$ git pull --rebase super release20171031　　←最新を取得。組織リポジトリの開発用ブランチが「release20171031」となっている想定。
```

### マージとリベース
* どちらも、別環境また別ブランチからローカルブランチへソースを統合する処理。  
ただし、少し考え方が異なるので注意。好きな方をお選びください。  
　
    * マージ`git merge <branch1> <branch2>`  
マージ元のコミット差分を、マージ先へ新しいコミットを作って更新する。  
合体！  
　
    * リベース`git rebase <branch1> <branch2>`  
マージ元のコミット差分そのものを、マージ先へ持っていき更新する。付け替える。  
まず一時保存して  
付け替える！  



### Gitの履歴を追随する
* pushする前に、現在のチームの最新を自分のリポジトリにマージする必要がある。  
この工程を踏まないと履歴がずれるため、プルリク時に詰まる。
* いつやるか？　~~今でｓ~~pushする時でしょ！
* どうやるか？　これも様々な方法論があるものの、次の通りでOK。
    1. 作業前のコミット履歴のままのブランチへ変更  
        ```
        (develop)$ git checkout master　　←　masterでなくても良いが、ここで作業はしていない想定なので利用する
        ```
    1. 組織リポジトリからpullする
        ```
        (master)$ git pull super release20171031
        ```
    1. 作業ブランチへ移動
        ```
        (master)$ git checkout develop
        ```
    1. 必要があれば変更分ソースを一時的に逃避
        ```
        (develop)$ git stash
        ```
    1. マージまたはリベース処理を行う
        ```
        (develop)$ git rebase master develop
        or
        (develop)$ git merge master develop
        ```
        * ちなみに、ここまで全てをコマンド一つでやることもできる
        ```
        (develop)$ git pull super release20171031
        or 
        (develop)$ git pull --rebase super release20171031
        ```
    1. 競合したら頑張る
    1. リモートへあげる
        ```
        (develop)$ git push origin develop
        ```

　  
　  

### コミット履歴
* Gitの持つ情報は基本的にファイルそのものというより、コミット履歴です。  
* 後から見直す時、こんなコマンドもあります。
```
$ git log --pretty=format:"%h %s" --graph
```
こんな風に出力されます。
```
　* 0a66b75 DA層をEntityに、Service追加
　* 89624cc 一般的なMVC形式で実装
　*   a819ae5 Merge pull request #4 from Nomura_Hiroyuki/master
　|\
　| * 9fd65ae 不足ファイル追加
　|/
　*   b12fae4 Merge pull request #3 from Nomura_Hiroyuki/master
　|\
　| * 361d344 add REST API
　|/
　*   c26f8c7 Merge pull request #2 from Nomura_Hiroyuki/master
　|\
　| * a9142e1 Update README.md
　* |   a012986 Merge pull request #1 from Nomura_Hiroyuki/master
　|\ \
　| |/
　| * 6136250 sample
　|/
　* 80e5fad first commit
```
GUIやGitHub上でも見れるのであまり使わないかも。
* 一度コミットしたけど、その後ちょっとした差分が出てしまった！コミット分けたくない！！  
これをどうぞ
```
$ git commit <ファイル名> --amend
```
`--amend`オプションで、前回のコミットに付け加える事ができます。
