# IMLP478
training

<Note>

===========================================================

# Git 上傳作業步驟整理

這是一組在 D 槽下 clone 專案並上傳（push）作業的完整流程說明。

## 步驟與指令說明

### 1. Clone 專案到本機
```bash
git clone https://github.com/fishcake-chris/IMLP478.git
```
- 把 GitHub 上的遠端倉庫（repository）完整複製一份到本地電腦
- 執行後會在目前所在目錄下產生一個 `IMLP478` 資料夾，裡面包含完整的 git 歷史紀錄

### 2. 切換到 D 槽
```bash
cd d:
```
- 在 Windows 命令提示字元（cmd）中，切換磁碟機代號要用這種寫法（不是 `cd D:\`）
- 注意：如果你已經在 D 槽底下操作，這行其實可以省略；通常是先 `d:` 切換磁碟，再 `cd` 切資料夾

### 3. 進入專案資料夾
```bash
cd IMLP478
```
- 進入剛剛 clone 下來的專案目錄，之後的 git 指令都要在這個資料夾內執行（因為 `.git` 設定檔在這裡）

### 4. 查看分支
```bash
git branch
```
- 列出本地所有分支（branch），並標示目前所在的分支（前面會有 `*` 符號）
- 純粹是確認一下自己在哪個分支上，不會做任何變更

### 5. 查看狀態
```bash
git status
```
- 顯示目前工作目錄的狀態：
  - 哪些檔案被修改過但還沒加入暫存區（unstaged）
  - 哪些檔案是新增但 git 還不認識（untracked）
  - 目前在哪個分支

### 6. 加入暫存區
```bash
git add .
```
- 把「目前資料夾下所有」有變動或新增的檔案，加入暫存區（staging area）
- 這是提交前的準備動作，代表「這些檔案我要一起提交」

### 7. 再次確認狀態
```bash
git status
```
- 再檢查一次，確認剛剛 `git add .` 有沒有成功把檔案加入暫存區（這時檔案應該會顯示為綠色/"Changes to be committed"）

### 8. 提交變更
```bash
git commit -m "Upload HW1"
```
- 把暫存區的內容正式建立一個「版本快照」（commit），並附上說明文字 `"Upload HW1"`
- ⚠️ 注意：引號要用一般的直引號 `"..."`，不要用中文彎引號 `“...”`，否則終端機容易報錯

### 9. 推送到遠端
```bash
git push
```
- 把本地的 commit 上傳到 GitHub 遠端倉庫，這樣網頁上才看得到你的更新
- 如果是第一次 push 或分支沒有設定追蹤（tracking），可能需要用：
  ```bash
  git push -u origin 你的分支名稱
  ```

## 小提醒

- Clone 指令只需要單一網址：
  ```bash
  git clone https://github.com/fishcake-chris/IMLP478.git
  ```

===========================================================

# 避免 .ipynb_checkpoints 資料夾再跑出來

`.ipynb_checkpoints` 是 Jupyter Notebook 自動產生的暫存資料夾，不需要（也不應該）被上傳到 GitHub。以下是完整處理步驟：

### 1. 從 git 追蹤中移除（只移除追蹤，不刪本機檔案）
```bash
git rm -r --cached .ipynb_checkpoints
```
- `git rm` = 刪除檔案
- `-r` = 遞迴刪除（資料夾內可能有多個檔案）
- `--cached` = **只從 git 的追蹤記錄中移除**，本機硬碟上的實體資料夾不會被刪除

### 2. 建立 `.gitignore` 檔案

在專案根目錄（例如 `D:\IMLP478\IMLP478`）新增一個檔名為 `.gitignore` 的檔案，內容加入：
```
.ipynb_checkpoints/
```
這樣設定之後，git 就會「無視」這個資料夾，之後執行 `git add .` 或 `git status` 都不會再抓到它。

### 3. 加入並提交 `.gitignore`
```bash
git add .gitignore
git commit -m "Ignore ipynb checkpoints"
```

### 4. 推送到遠端
```bash
git push
```

完成以上步驟後，`.ipynb_checkpoints` 資料夾就會從 GitHub 上消失，且以後也不會再被重新加入追蹤。

===========================================================

# jupyter notebook 設定
```
jupyter_notebook_config.py 在 win10 路徑內容改成 d: 即可,
c.ServerApp.notebook_dir = 'd:'

jupyter_notebook_config.py 在 win11 路徑內容要改成 D:\,
c.ServerApp.notebook_dir = 'D:\'
```
===========================================================

# Python 資源

https://steam.oxxostudio.tw/category/python/basic/format.html

===========================================================

# 機器學習資源

(Kaggle)
Kaggle 是全球最大的資料科學與機器學習社群平台，於 2017 年被 Google 收購。它為 AI 研究人員、數據分析師與工程師提供了一個集競賽、數據集、免費算力及學習資源於一體的完整生態系統。

https://www.kaggle.com/



(coursera 線上教學平台 - 吳恩達 教授)

https://www.coursera.org/

===========================================================

