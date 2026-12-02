---
sidebar_position: 11
sidebar_label: 暫存區
---

# 暫存區

## 送入暫存

### git add

將變更檔案加入暫存區 (stage)

```shell
# 單一檔案加入暫存區
git add <檔案名稱>

# 將全部檔案加入暫存區
git add . # 或是 git add -A
```

## 索引移除與搬移

### git rm

刪除與取消追蹤

```shell
# 僅取消追蹤，保留本機檔案
git rm --cached <file>

# 徹底刪除檔案(工作區 + 暫存區)
git rm <file>

```

### git mv

```shell
# 重新命名
git mv <old_name> <new_name>

# 移動
git mv <file> <target_folder>
```

:::note

#### 大小寫更名

MacOS 預設系統不區分大小寫。如果直接使用 linux 的 `mv` 來改名，Git 不會偵測到變更。故使用 git mv 確保可以產生異動

```shell
git mv index.js Index.js
```

:::
