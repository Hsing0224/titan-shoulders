---
sidebar_position: 12
sidebar_label: 本機儲存庫
---

# 本機儲存庫

## 建置與環境設定

### git init

初始化

```shell
git init [<directory>]

# 一般都是進入目錄來做 git 的初始化
cd ~/my_project
git init

# 指定目錄位置
git init my_project
```

### git config

```shell
# 在初始化預設分支名稱為 main
git config --global init.defaultBranch main

# push 時自動建立遠端分支
git config --global push.autoSetupRemote true

# push 時順便推 tag
git config --global push.followTags true

# 指定編輯器為 vscode
git config --global core.editor "code --wait"

# 確認全域設定是否生效
git config --global --list

# git log, git diff, git show，使用 bat 檢視
git config --global core.pager "bat"

# git pull 使用 rebase
git config --global pull.rebase true

# 預設開啟遠端分支刪除，自動清理本地分支
git config --global fetch.prune true
```

#### alias

利用 alias 來客製指令

```shell
# git amend，將暫存區的檔案加入上一個 Commit 裡，且不修改原本的 Commit 訊息
git config --global alias.amend "commit --amend --no-edit"

# git last，查看最近一次 Commit 詳細內容
git config --global alias.last "log -1 HEAD"
```

:::note
要刪除的話，則輸入

```shell
git config --global --unset alias.名稱
```

或是直接到 `~/.gitconfig`，將其刪除
:::

## 提交與標記

### git commit

將暫存區的變更正式紀錄並形成一個歷史節點

```shell
# 一般都會加上 -m，輸入單行的描述
git commit -m "不打 -m 就會開啟編輯介面來輸入訊息"
```

:::note 我還沒上車
送出 `git commit` 後才發現有檔案漏加入，可以將檔案放置暫存區後輸入 `--amend` 參數，將檔案加入上一個 Commit

```shell
git commit --amend
```

:::

### git tag

在某個 Commit 上貼上一個標籤。通常用於版號的標記。

- 輕量標籤：直接指到 Commit ID。個人本機臨時書籤、重構前的錨點
- 附註標籤：先建立獨立的 Tag 物件，再指到 Commit ID。正式發版、觸發 CI/CD 部署

```shell
# 列出所有標籤
git tag -l

# 列出 v1 開頭的標籤
git tag -l "v1.*"

# 刪除本機標籤
git tag -d v0.7.0

# 當前 HEAD 建立附註標籤
git tag -a v0.9.0

# 針對某個 Commit ID 補打附註標籤
git tag -a v0.8.0 a1b2c3

# 標準寫法
git tag -a v1.0.0 -m "Release v1.0.0: 正式版上線"

# 如果有 -a 與 -m，可以省略 -a
git tag v1.0.1 -m "Hotfix v1.0.1: 修正登入驗證錯誤"
```

:::note
設定 `git push` 自動推送附註標籤

```shell
git config --global push.followTags true
```

:::

:::danger
**不要用 -f 竄改已公開的標籤**：如果真的要調整可以遞增小版號。避免團隊成員本地程式碼內容混亂。
:::

## 歷史查詢與除錯

### git log

檢視提交歷史紀錄

```shell
# 每一個 Commit 以單行呈現
git log --oneline

# 檢視最近的 N 筆紀錄
git log -3

# 視覺化查看分支線圖
git log --graph --oneline --all
# --all 顯示 repo 內所有分支的歷史紀錄，沒加就只看得到當前分支的紀錄

# 檢視每次 Commit 修改了哪些程式碼
git log -p

# 搜尋包含關鍵字的 Commit 訊息
git log --grep="fix bug"
```

#### 客製化

利用 alias 來將一些 git log 參數設定好，方便檢視

```shell
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset'"
```

- `--color`: 強制輸出顏色
- `--abbrev-commit`: 將 Commit Hash 縮短為前 7 碼
- `--pretty=format:'...'`: 自訂輸出的欄位、排版、顏色
  - 顏色
  - Git 變數
    - `%h`: Commit Hash 短代碼
    - `%d`: 分支
    - `%s`: Commit 標題
    - `%cr`: Commit 的相對時間
    - `%an`: 作者

### git show

檢視指定的 Commit 詳細內容

```shell
# 檢視最近一次 Commit 內容
git show

# 指令 Commit Hash
git show a1b2c3

# 只看異動哪些檔案
git show --name-only

# 只看異動幾行
git show --stat

# 檢視 HEAD 的前一個 Commit
git show HEAD~1
```

:::note
`--stat` 此參數是用來產生差異統計。<br />
常用的指令有：

- git log --stat
- git diff --stat
- git show --stat
- git merge --stat
- git apply --stat
  :::

### git blame

用於逐行檢視檔案內容，標示每一行最後是誰、哪一個 Commit、於何時修改的。

```shell
git blame <file>
```

:::note
用 GitLens 這類套件比較實用。
:::

### git bisect

利用二元搜尋法來進行排查某個現象是在哪個 Commit ID 產生。

```shell
# 啟動二元搜尋模式
git bisect start

# 在目前的 HEAD 標記是壞的
git bisect bad

# 標記過去某個 Commit Hash / Tag 是正確的
git bisect good v1.2.0

# 反覆測試並回饋結果，最後會到源頭
git bisect good
# git bisect bad

# 結束排查回到原本分支
git bisect reset
```

:::note 抓漏與歷史追溯的對應指令
| -- | -- | -- |
| 只知道「現象 / Bug」 | `git bisect` | 折半切換版本實測 |
| 已知「檔案中的某幾行程式碼」 | `git blame` | 逐行標記最後修改者 |
| 已知「某個函式名或特定字串」 | `git log -S "keyword"` | 搜尋程式碼增減紀錄 |
:::

## 分支與多工目錄

### git branch

以當前狀態複製出一個獨立的開發環境，修改和調整不會影響到主線的狀態。

```shell
# 建立一個新的分支(但還是停留在原本分支)
git branch <分支名稱>

# 安全刪除分支，如果還沒被合併會提醒
git branch -d <分支名稱>
# 強制刪除分支為 git branch -D <分支名稱>

# 更改當前分支名稱，-m 為 --move
git branch -m <新分支名稱>
# 改指定分支名稱 git branch -m <舊分支名稱> <新分支名稱>
# 強制改名： -m 改為 -M

# 列出所有分支
git branch -a
```

:::note
使用 `git branch` 建立分支，Git 只是先建立，工作環境還是在原本的分支。<br />
若想建立好直接切換過去，可以使用

```shell
git checkout -b <分支名稱>

# 較推薦此寫法
git switch -c <分支名稱>
```

:::

### git switch

專門用來切換 Git 分支

```shell
git switch <分支名稱>

# 切回上一個分支
git switch -

# 建立分支並切換過去
git switch -c <分支名稱>
```

### git worktree

共用一個 .git 儲存庫。在多個資料夾被打開，且在不同的分支上。

```shell
# 建立 worktree
git worktree add <新資料夾路徑> <現有分支名稱>
# 使用 feat/login 來建立一個 hotfix 資料夾
git worktree add ../hotfix feat/login

# 依照 feat/cart-ui 來建立 new-cart-ui 資料夾，並且建立和切換至新分支 feat/new-cart-ui
git worktree add -b feat/new-cart-ui ../new-cart-ui feat/cart-ui

# 檢視目前所有的 worktree
git worktree list

# 移除 worktree
git worktree remove <資料夾路徑>
git worktree remove ../hotfix
```

:::tip

- 同一個分支**不能**同時存在於兩個 Worktree 中
- 如果有未 Commit 的修改，Git 會阻止刪除動作。如果確定要刪除可以加上 `-f` 來強制刪除
  ```shell
    git worktree remove -f ../hotfix
  ```
- 忘記用 remove 指令直接將資料夾刪除，Git 的紀錄還是保留該 worktree，可以使用 `git worktree prune` 清理已經找不到的資料夾
  :::

### git checkout

該指令在 Git 同時掌管切換分支、不可逆的覆蓋檔案兩項職責。現在已經拆分成 `git switch` 與 `git restore` 來處理。

- 移動 HEAD：切換分支或檢視過去某個 Commit / Tag
- 還原檔案內容：捨棄工作區尚未暫存的變更

| 舊指令                          | 現代對應指令                         | 用途                                                    |
| ------------------------------- | ------------------------------------ | ------------------------------------------------------- |
| `git checkout <branch>`         | `git switch <branch>`                | 切換指定分支                                            |
| `git checkout -b <new_branch>`  | `git switch -c <new_branch>`         | 建立並切換到新分支                                      |
| `git checkout -`                | `git switch -`                       | 切回上一個分支                                          |
| `git checkout <hash>`           | `git switch --detach <hash>`         | 進入分離 HEAD 模式，檢視特定 Commit / Tag               |
| `git checkout -- <file>`        | `git restore <file>`                 | 捨棄尚未暫存區檔案                                      |
| `git checkout <hash> -- <file>` | `git restore --source=<hash> <file>` | 從指定 Commit / Tag / Branch 提取檔案覆蓋至目前工作目錄 |

## 整合與搬移

### git merge

將其他分支變更合併到目前的分支

```shell
# 合併回 main，需要先切到 main 分支下
git merge feat/login
```

如果開發期間沒有額外新進度， Git 會觸發 `Fast-forward`，不會產生合併節點。<br />
如果加上參數 `--no-ff`，則會產生一個合併節點。在看線圖時更能清楚辨識這個功能從哪裡切出去，哪裡合併進來。

#### 取消合併

如果合併時衝突太複雜想直接重來，或者是發現自己合錯分支，可輸入參數 `--abort` 來取消這次合併

```shell
git merge --abort
```

#### 衝突處理

因為 vscode 都有友善的介面。<br />
如果非 vscode 這類介面，解完衝突後

```shell
git add <檔案>
git commit
# 不用打任何訊息
```

### git rebase

在目標分支(通常是 `main`)已有別人的新進度，如果用 git merge 則會產生一個合併節點。<br />
如果為了讓線圖呈一直線，就可以使用 git rebase。<br />
運作原理是：

1. 先將此分支的 Commit 暫存
2. 把分支的起始點移至目標分支最新的位置
3. 再把暫存的 Commit 依序放上去

:::note
與 git merge 的觀念不一樣。<br />
git rebase 不是直接在 main 分支執行，而是先把分支的起始點移動到 main 的最頂端，再讓 main 直接用 `Fast-forward`，不產生額外的合併節點
:::

```shell
# 先確保 main 分支為最新狀態後，在自己分支，將該分支的 Commit 起始點移至 main 最新的位置
git rebase main

# 解完衝突，已經順利將分支的 Commit 起始點接到 main 最新的位置
git switch main
git merge feat/login
```

#### 互動模式

使用 `git rebase -i <指定位置>`，來將當前到指定位置的 Commit 做美化和整理。<br />
互動模式時，Commit 前會有操作指令。

- pick: 保留。不做任何修改，直接套用。
- reword: 修改訊息。保留這個 Commit 的檔案變更內容，但要修改 Commit Message。
- edit: 暫停並編輯內容。可將此 Commit 拆解多個更小的 Commit，處理完後輸入 `git rebase --continue` 繼續。
- squash: 合併 Commit。融合至上一筆 Commit 中，可以手動合併和編輯成一段新的訊息。
- drop: 刪除。捨棄這個 Commit。該 Commit 的檔案變更和歷史紀錄皆會捨棄。
- fixup: 靜默合併 Commit。與 `squash` 一樣功能，差別在直接捨棄自己的 Commit 訊息，只保留上一筆的訊息。

:::tip
在互動模式下列出的 Commit，上至下是舊到新的 Commit
:::

#### 衝突處理

解完衝突後

```shell
git add <檔案>
git rebase --continue
```

#### 取消合併

如果過程太過複雜要放棄，可輸入參數 `--abort` 來取消這次合併

```shell
git rebase --abort
```

:::danger 不要把 rebase 過的分支強行推上遠端
rebase 會重寫歷史(Commit ID 會被改變)，觸發改變 Commit ID 計算的元素有：

- 檔案的內容
- Commit 訊息
- 作者與提交時間
- 父節點 (上一筆 Commit)
  因為 git rebase 會移動分支的起始點。故父節點和提交時間就改變了。<br />
  而 Git 是認 Commit ID，如果把 rebase 過的分支推上遠端(正常狀況是推不上去，但如果使用 `git push -f` 來強制推上遠端)，其他人的本地歷史與遠端不同，這時其他人執行 git pull 時，Git 會判斷這是兩條不同的歷史並強行要合併，將會觸發大量的衝突要處理。<br />
  故只能用於**只有一個人在開發的分支**
  :::

### git cherry-pick

將其他分支一個或多個 Commit 的變更內容複製到目前分支。

```shell
# 取單一 Commit
git cherry-pick <Commit ID>

# 取多個 Commit，建議由舊到新排列，減少程式碼衝突
git cherry-pick <Comm ID 1> <Comm ID 2> <Comm ID 3>

# 假設 Commit 舊到新為 A -> B -> C -> D
# 連續多個
git cherry-pick B..D

# 連續多個且含 B
git cherry-pick B^..D
```

#### 參數

- `-x`: 自動在結尾加上一行 (cherry picked from commit `<原始Hash>`)，以利追查
- `-n` 或 `--no-commit`: 先套用至暫存區，不自動建立 Commit
- `-e`: 建立 Commit 前開啟文字編輯器改 Commit 訊息
- `-ff`: Fast-forward，當所在的分支最新節點 HEAD，為要取 Commit 的父節點(目標分支由這個節點開分支出去)，可以使用此參數，不會額外產生新的 Commit ID

:::note 發生衝突並解完時

```shell
git add src/app.ts

# 繼續進行 cherry-pick
git cherry-pick --continue

# 捨棄當前的 Commit，往下一個繼續
git cherry-pick --skip

# 退出，保留已經取好的 Commit，當下有衝突的 Commit 會在暫存區
git cherry-pick --quit

# 放棄 cherry-pick，回到尚未開始的狀態
git cherry-pick --abort
```

:::

## 退回、救援與儲藏

### git reset

在本機拆除 Commit 的指令。<br />
以 HEAD 為指標，強制移動到過去某個特定版本。且退回時會將異動的檔案保留至工作區。

```shell
git reset HEAD^
# git reset HEAD~1

# 回至某個 Commit ID
git reset 1a2b3c4
```

#### 決定退回程式碼的處理方法

git reset 有三個參數，來決定執行指令後程式碼的處理方法

- `--mixed`: 預設值。清空暫存區，但保留檔案變更。
- `--soft`: 保留暫存區和檔案變更。
- `--hard`: 捨棄暫存區與檔案變更，等於直接回到該 Commit ID 的狀態。

### git revert

當變更已經推上遠端儲存庫，如果使用 git reset 會篡改歷史，導致團隊會有衝突且不知道該如何處理。<br />
git revert 的概念為負負得正，會建立一個 Commit 來覆蓋之前的變更，故紀錄是繼續往下走。

```shell
git revert a1b2c3d

# 撤銷上一個 Commit
git revert HEAD
```

:::note 撤銷上一個 Commit 為什麼不是 HEAD^
git reset 的退回上一個 Commit 是使用 `git reset HEAD^`，為什麼 git revert 則是 `git revert HEAD`<br />
這差別在兩個指令的語意：

- git reset: 時光機，將 HEAD 回到哪一個 Commit，故如果要回到前一個之前，是要跳到倒數第二個。
- git revert: 把目標 Commit 做反向操作。所以要回到上一個 Commit，則是將最新的 Commit 做反向操作。
  :::

#### 連續 revert

```shell
git revert HEAD~3..HEAD
```

這是 Git 的範圍運算子。 `A..B`

- `..`:
- `A`: 起點，不包含。
- `B`: 終點，包含。

因此 `git revert HEAD~3..HEAD` 涵蓋了 3 個 Commit 點：

- HEAD~2: 倒數第三個 Commit
- HEAD~1: 倒數第二個 Commit
- HEAD: 最新 Commit

#### 先不用產生 Commit

`-n` (`--no-commit`) 會先把反轉的變更保留在暫存區，等確認後再自行 Commit

```shell
git revert -n a1b2c3d
git revert -n f9e8d7c

# 連續撤銷 3 個 Commit 且暫時不建立 Commit
git revert -n HEAD~3..HEAD
```

#### 撤銷合併節點

`-m` (`--mainline`) 是專門用來撤銷合併節點的指令。而且需要帶入 parent-number，來讓 Git 知道是要保留哪一邊

- 1: 當前分支原本的線
- 2: 被合併進來的線

```shell
git revert -m 1 <merge-commit-id>
```

:::note
如果連續 revert 中有合併節點，則 Git 會報錯。只能自行拆開處理。<br />
不過當 revert 了合併節點，後續要把分支再併進來，Git 會拒絕，因為這些變更已經合併過。只是你後來抵銷。
如果真的要再合併，只能 revert 你 revert 的合併節點。但這非常容易引發災難性的檔案衝突。<br />
**除非不得已，不然盡量避免去 revert 一個合併節點**
:::

#### 衝突處理

revert 時也可能會發生衝突，處理完衝突後

```shell
git add <檔案>

# 如果是連續 revert，則是執行 git revert --continue
git commit
```

### git reflog

Reference logs，記錄本機的 HEAD 與各分支所有移動軌跡。<br />
只要是 `commit`、`switch`、`reset`、`rebase`、`merge`、`pull`、`cherry-pick` 這些操作，都會被記錄至 `.git/logs/`。<br />
扮演救回誤刪、弄壞程式碼的最後手段。

```shell
git reflog
# 等同 git reflog show HEAD

# 限制只列出最近幾筆紀錄
git reflog -n 10


```

#### 情境

```shell title="還原錯誤"
# 找回出事前的 Commit ID
git reflog

# 將分支重置回該時間點
git reset --hard <hash>
```

```shell title="救回誤刪的分支"
# 找出該分支被刪除前最後的 Commit ID
git reflog

# 該 Commit 為起點，重新建立分支並切換過去
git switch -c <原分支名稱> <hash>
```

#### git reflog 的限制

- 純本機紀錄
- 只就得回 Commit 過的紀錄
- 預設保存期限為 90 天

### git stash

將工作目錄中尚未 Commit 的修改(包含已加入暫存區)，暫時收納起來，讓工作區回到上一個 Commit 後的乾淨狀態。

```shell
# 將目前修改的檔案暫存
git stash

# 連同全新建立、未被追蹤過的檔案都會收納進暫存區
git stash -u

# 可以加上註解方便辨識
git stash push -m "開發到一半的登入表單"

# 檢視所有暫存紀錄
# 代號會呈現 stash@{0}, stash@{1}, stash@{2}，數字愈小愈新
git stash list
```

:::note
要把全新建立、未追蹤檔案收納進暫存區，且要寫入註解：

```shell
git stash push -u -m '開發到一半的登入表單'
```

:::

#### 還原

```shell
# 將最新一次的收納放回至工作區，且該筆紀錄會從暫存清單刪除
git stash pop

# 與 git stash pop 差在會保留該筆紀錄
git stash apply

# 還原指定的暫存紀錄
git stash pop stash@{1}
```

#### 刪除

```shell
# 刪除指定的暫存紀錄
git stash drop stash@{1}

# 清空所有暫存紀錄
git stash clear
```
