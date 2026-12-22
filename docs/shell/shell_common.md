---
sidebar_position: 11
sidebar_label: 常用指令
---

# 常用的 shell 指令

## 檔案與目錄操作

### pwd

Print Working Directory 的縮寫，顯示目前所在的完整目錄路徑

### cd

Change Directory 的縮寫，切換目錄

- `cd /`: 根目錄
- `cd ~`: 回個人主目錄，也可以直接打 `cd`，不加上任何資訊
- `cd ..`: 回上一層
- `cd -`: 回上一個路徑

### ls

list 的縮寫，列出目錄下的檔案

- `ls -l`: 以長格式顯示，依序為檔案權限、連結數、擁有者、群組、檔案大小、最後修改時間、檔案名稱
- `ls -a`: 顯示所有檔案，包含 `.` 開頭的隱藏檔
- `ls -h`: 將檔案大小轉為好閱讀的單位
  - 小於 1024 bytes: 直接顯示 B
  - 1024 ~ 1MB: 自動轉為 K
  - 1MB ~ 1GB: 自動轉為 M
  - 1GB 以上: 自動轉為 G
- `ls -r`: 反向排序
- `ls -R`: 遞迴顯示，子目錄裡的檔案也會一起列出來
- `ls -t`: 依照檔案修改時間排序，最新會在上面
- `ls -S`: 按檔案大小排序
- `ls -F`: 在檔名後加上類型符號
  - `/`: 代表資料夾
  - `*`: 代表可執行檔
  - `@`: 代表連結
- `ls -m`: 以逗號分隔並橫向列出檔案

:::note
指令可以組合一起

```shell
# 可以寫成 ls -tr
ls -t -r
```

如果指令有排序上的衝突

```shell
# 會參考最後一個，所以這邊會以檔案大小排序 ls -S 來執行
ls -tS
```

:::

#### ls -l 深入解析

當輸入指令會依序顯示檔案權限、連結數、擁有者、群組、檔案大小、最後修改時間、檔案名稱

1. 檔案權限，以 `drwxr-xr-x` 來舉例：
   - 第一個字元代表類型
     - `d`: 代表資料夾
     - `-`: 代表普通檔案
     - `l`: 代表符號連結(Link)
   - 後續 9 碼，每 3 個為一組，依序分別是擁有者、群組、其他人
     - `r`: 讀取
     - `w`: 寫入
     - `x`: 執行
     - `-`: 無權限

2. 連結數：下面還有多少個子目錄
3. 擁有者：檔案的主人
4. 群組：所屬群組
5. 檔案大小：數字代表大小(Bytes)，想要好讀需要加上 `-h`
6. 最後修改時間

- 今年修改，會顯示「月、日、時間」
- 距今超過半年，會顯示「月、日、年份」
- 使用 `ls -lT`，`T` 會顯示完整的時間資訊，包含秒和年份

### mkdir

Make directory 的縮寫，建立目錄

#### 建立多層目錄

```shell
mkdir -p project/src/assets
```

#### 一次建立多個資料夾

```shell
mkdir docs images videos
```

```shell
mkdir -p project/{docs,images,videos}
```

#### 顯示執行進度

```shell
mkdir -pv project/{docs,images,videos}
project
project/docs
project/images
project/videos
```

### touch

建立一個檔案，也可以修改檔案的時間戳記

### cp

Copy，複製檔案

#### 複製整個目錄

```shell
cp -r project_folder project_backup
```

#### 避免覆蓋現有檔案

使用 `-i`，如果有相同檔名，會詢問是否覆蓋

```shell
cp -i photo.jpg ~/pictures/
終端機詢問：overwrite ~/Pictures/photo.jpg? (y/n)
```

:::tip
輸入 `type cp`

- `cp is /bin/cp`: 則為系統未保護，建議可建立保護機制
- `cp is an alias for cp -i`: 則表示有將 `cp` 指令建立覆蓋的詢問機制
  :::

```shell
# 不覆蓋模式，有相同檔名則直接跳過
cp -n photo.jpg ~/pictures/
```

### mv

移動檔案，與 `cp` 一樣有不覆蓋檔案的保護機制

```shell
# 覆蓋前會先詢問
mv -i source.txt target.txt

# 若目標資料夾有相同檔案，則直接跳過
mv -n photo.jpg pictures/
```

:::tip
與 `cp` 一樣，可以將 `-i` 做為保護機制
:::

### rm

#### 安全機制

- `-i` (interactive): 每刪除一個檔案都會詢問一次 `(y/n)`
- `-I` (大寫 I): 這是折衷方式。只有刪除 3 個以上檔案或遞迴刪除(`-r`)時詢問一次

#### 刪除空目錄

只刪除空的資料夾

```shell
rm -d folder/
```

#### 刪除目錄

- `-r` (recursive): 刪除資料夾及其子目錄的檔案
- `-f` (force): 強制刪除。檔案唯讀也不會詢問與不存在也不會報錯

:::danger
傳說中的大魔王，真的需要執行前請先再三檢查路徑，可以養成先使用 `ls`，確認檔案後再換成 `rm` 的習慣

```shell
ls
rm -rf
```

:::

## 文字內容處理與檢視

### cat

concatenate 的縮寫，指令功能為讀取並輸出內容<br />
如果有需要長文來引入，可以使用 `cat` 來將長文輸出至命令列

```markdown title="long-text.md"
這是一串很長的描述
```

```shell
"$(cat './long-text.md')"
```

:::tip
前後一定需要加上雙引號
:::

### less

分頁瀏覽檔案，使用快捷鍵操作瀏覽

- `Space` / `f`: 下一頁
- `b`: 上一頁
- `j` / `k`: 往下/往上一行
- `G`: 跳到最後
- `g`: 跳到第一行
- `/`: 向下搜尋
- `?`: 向上搜尋
- `n` / `N`: 搜尋下一個/上一個
- `q`: 離開

### grep

名稱來自 vi 的命令 g/re/p（global regular expression print）

#### flag

- `-i`: 忽略大小寫
- `-r` / `-R`: 遞迴搜尋整個目錄
- `-v`: 反向，只顯示不符合的行

```shell
在 server.log 中尋找 error 關鍵字
grep "error" server.log

搭配管線，將 less 的內容交給 grep 過濾（尋找設定檔中的 port）
cat config.yaml | grep "port"

在當前目錄及所有子目錄下，尋找包含 "Angular" 字眼（不分大小寫）的檔案內容
grep -ir "angular" .
```

## 環境變數與腳本套用

### echo、export、unset

- echo: 輸出/執行
- export: 將變數提升爲環境變數
- unset: 刪除變數

```shell
echo "export HELLO="World""
# World
echo $HELLO

# 刪除該環境變數
unset HELLO
```

### source

簡寫為 `.`，當腳本有修改，使用 `source` 來套用設定

```shell
# 也可以寫 . ~/.zshrc
source ~/.zshrc
```

## 系統權限與管理

### sudo

Superuser DO 的縮寫，以系統管理員(root)的權限指令

### chmod

Change Mode 的縮寫，更改檔案的讀取、寫入、執行權限

#### 數字法

利用三個數字分別代表「擁有者、群組、其他人」

- `r` (讀取)：4
- `w` (寫入)：2
- `x` (執行)：1
- 無權限：0

常見數字組合：
| 數字 | 權限內容 | 意義 |
| :-- | :-- | :-- |
| 7 | 4+2+1 | rwx (讀寫執行全開) |
| 6 | 4+2+0 | rw- (可讀寫，不能執行) |
| 5 | 4+0+1 | r-x (可讀與執行，不能修改) |
| 4 | 4+0+0 | r-- (唯讀) |

#### 符號法

直接使用符號來指定對象、動作、權限

- 對象：`u` (擁有者)、`g` (群組)、`o` (其他人)、`a` (全部，如果沒寫等於全部)
- 動作： `+` (加入)、 `-` (移除)、 `=` (覆寫)
- 權限： `r`, `w`, `x`

```shell
#將當前目錄設定為全開，群組、其他人一律強制改為唯讀
chmod u=rwx,go=r .
```

### top

顯示目前系統正在執行的程式、CPU、記憶體用量，可以按 `q` 離開

### lsof

List Open Files 的縮寫，列出開啟的檔案，可以看到目前有哪些檔案佔用資源<br />
可以獲取 `PID` (行程識別碼) 來做其他動作

```shell
找該 port 有沒有被佔用，-i 為網路連線
lsof -i :8080
```

### kill

其功能為發送訊號，只是訊號為終止訊號，而訊號常用的有：

| 指令  | 功能                                                             |
| :---- | :--------------------------------------------------------------- |
| `-15` | 預設值，先通知準備關閉，程式會先將資料寫入後釋放資源             |
| `-9`  | 強制關閉                                                         |
| `-1`  | 重啟，如果在網頁伺服器修改設定檔，可以使不中斷連線重新讀取設定檔 |
| `-19` | 暫停。 `Control + Z`                                             |
| `-18` | 繼續。 相當於 `fg`、`bg`                                         |

如果要將 port 釋放，則可以使用

```shell
kill <PID>
```

### jobs

查看目前所有在背景的工作

```shell
jobs
```

:::note
加上 `-l` 可以同時顯示 Job ID 和 PID
:::

#### 任務狀態

| 狀態               | 說明                                    |
| :----------------- | :-------------------------------------- |
| Running            | 執行中                                  |
| Stopped、Suspended | 已暫停                                  |
| Done               | 已完成                                  |
| Terminated         | 被系統或使用者強制結束                  |
| Killed             | 此工作被消滅                            |
| Exit n             | 因為發生錯誤而導致退出， n 代表錯誤代碼 |

:::tip
通常只會看到 Running 和 Stopped (Suspended)，其餘為系統為了呈現報告而列出(工作皆已發生且結束)，再下一次輸入 `jobs`，則不會再看到
:::

### bg

讓程式暫停並放至背景，快捷鍵為 `Control + Z`

:::note
當後面加上 `&`，則為直接在背景執行

```shell
npm run dev &
```

或者是讓他在背景繼續執行

```shell
# 會在 jobs 中帶有 + 的工作直接繼續
bg

bg %<JOB_ID>
```

:::

### fg

把工作拉回前台繼續執行

```shell
fg %<JOB_ID>
```

:::note
如果直接打 `fg`，則是將 `job` 裡呈現帶有 `+` 的工作拉回前台
:::

### sleep

讓程式佔用一個序列(原地發呆)，單位是秒

```shell
sleep <Seconds>
```

## 其他

### man

Manual 的縮寫，可以使用 `man 指令名稱`，來看到該指令的詳細說明
