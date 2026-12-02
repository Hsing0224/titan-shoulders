---
sidebar_position: 10
sidebar_label: 工作區
---

# 工作區

## 狀態檢視與比對

### git status

檢視工作目錄與暫存區的狀態

```shell
# 一般會用這樣直接檢視
git status

# 簡短模式。M 代表已修改、?? 代表未追蹤
git status -s
```

### git diff

比對現有檔案修改前後的差異

```shell
git diff

# 當檔案已經加入暫存區，就要帶 --staged 參數才可以檢視差異
# 或是 git diff --cached
git diff --staged
```

:::note
git diff 是比對現有檔案，變更前後的差異。如果是全新檔案，因為還沒被 Git 追蹤，則不會在 git diff 顯示
:::

## 變更還原與清理

### git restore

捨棄檔案變更，或是將檔案移出暫存區

```shell
# 捨棄本機修改
# 或 git checkout -- <檔案名稱>
git restore <檔案名稱>

# 移出暫存區
# 或 git reset HEAD <檔案名稱>
git restore --staged <檔案名稱>
```

:::note
雙連字號 `--`，代表為 **參數解析到此為止，後面的字串請全部視為檔案路徑**
:::

### git clean

用來刪除目錄中未被 Git 追蹤的檔案與資料夾。<br />
會有兩種維度的參數：

#### 參數

- `-n`: 只預覽，不刪除
- `-f`: 強制執行刪除
- `-i`: 進入互動選單來手動挑選刪除項目
- `-d`: 連同未追蹤的資料夾一起清(預設不清資料夾)
- `-x`: 連 .gitignore 忽略的檔案一起清
- `-X`: 只清 .gitignore 忽略的檔案(保留新建還沒 `git add` 的檔案)
- `-e`: 忽略規則

:::note
因為 `-x` 與 `-X` 會與 .gitignore 相關，而有些檔案雖然忽略但不能刪除。例如 `.env`，<br />
此時就可以用 `-e` 來忽略掉這些檔案

```shell
# -x 是連 .gitignore 檔案一起清，所以是要忽略
git clean -fdx -e '.env*' -e '*.log'

# -X 是只清 .gitignore 忽略的檔案，這時是要排除掉
git clean -fdX -e '!.env*' -e '!*.log'
```

:::

:::danger
git clean 會直接將檔案刪除(不會進垃圾桶)，而且因為未被追蹤，故沒有歷史可以復原。<br />
刪除前請先加上 `-n` 確認。
:::

```shell
# 先預覽有哪些要刪除的檔案
git clean -n

# 確認後連同未追蹤的檔案資料夾一併刪除
git clean -fd

# 刪除特定路徑下未追蹤檔案與資料夾
git clean -fd <路徑>
```

:::note

#### 重置工作區

想要回到最新 commit 狀態

```shell
# 把已追蹤的檔案強制退回 HEAD 狀態
git reset --hard HEAD
# 未追蹤檔案與資料夾清空
git clean -fd
```

:::

### .gitignore

讓 Git 忽略檔案的設定檔，文件使用 glob 語法來撰寫
:::tip
.gitignore 只能忽略尚未被 Git 追蹤的檔案
:::

可以建立全域的 .gitignore

```shell title="~/.gitignore_global"
# --- 系統檔案 ---
DS_Store
Thumbs.db

# --- 備份檔案 ---
*~

# --- 前端開發相關 ---
node_modules/
dist/
.npm/
npm-debug.log*
pnpm-debug.log*

# --- 壓縮檔與日誌 ---
*.log
*.gz
*.7z
*.rar
*.zip
**/.claude/settings.local.json
```

:::note
建立全域的 .gitignore_global，記得告訴 Git 套用設定

```shell
git config --global core.excludesfile ~/.gitignore_global
```

:::

#### 追蹤到不該追蹤的檔案

先清除 Git 暫存快取，重新讓 .gitignore 生效

```shell
# 移除 Git 追蹤快取，並補規則至 .gitignore
git rm -r --cached .
```
