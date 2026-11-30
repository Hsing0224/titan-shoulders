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

### git mv / git rm

與 Linux 的指令一樣功能，只是如果已被 Git 所追蹤，則需要(以 mv 為例)

1. 刪除了該檔案
2. 新增未追蹤檔案
3. 加入暫存區
   此時 Git 才可以推斷為改名的動作。<br />
   而 `git mv` / `git rm`，則是將這一些操作直接處理至暫存區。

:::note

```shell
# 搭配 --cached，則是告訴 Git，只從追蹤清單中移除，但保留我電腦上的實體檔案
git rm --cached
```

:::
