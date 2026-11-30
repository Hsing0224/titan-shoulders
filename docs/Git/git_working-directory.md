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

比較現有檔案修改前後的差異

```shell
git diff

# 當檔案已經加入暫存區，就要帶 --staged 參數才可以檢視差異
git diff --staged # 或是 git diff --cached
```

:::note
git diff 是比較現有檔案，變更前後的差異。故如果是全新檔案，因為還沒被 Git 追蹤，則不會在 git diff 顯示
:::

## 變更還原與清理

### git restore

捨棄檔案變更，或是將檔案移出暫存區

```shell
# 捨棄本積修改
git restore <檔案名稱> # 或 git checkout -- <檔案名稱>

# 移出暫存區
git restore --staged <檔案名稱> # 或 git reset HEAD <檔案名稱>
```

:::note
雙連字號 `--`，代表為 **參數解析到此為止，後面的字串請全部視為檔案路徑**
:::

### git clean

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
