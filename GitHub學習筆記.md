# GitHub 學習筆記 - 完整複習指南

## 📚 目錄
1. [基本概念](#基本概念)
2. [安裝與設定](#安裝與設定)
3. [Git 基本指令](#git-基本指令)
4. [完整操作流程](#完整操作流程)
5. [常見問題](#常見問題)
6. [重要觀念整理](#重要觀念整理)

---

## 基本概念

### 什麼是 Git？
- **Git** = 版本控制工具（安裝在你電腦上）
- 可以記錄程式碼的所有修改歷史
- 像是程式碼的「時光機」

### 什麼是 GitHub？
- **GitHub** = 儲存程式碼的雲端平台（網站）
- 可以備份、分享、協作
- 就像「程式碼的 Google Drive」

### 什麼是 Repository（儲存庫）？
- **Repository** = 有「記憶功能」的專案資料夾
- 不只有現在的檔案，還記得所有歷史
- 可以追蹤每次修改、回到過去的版本

### Git 和 GitHub 的關係
```
Git（工具）+ GitHub（平台）= 完整的版本控制系統

就像：
筆（Git）+ 筆記本（GitHub）
相機（Git）+ 相簿（GitHub）
```

---

## 安裝與設定

### 1. 下載並安裝 Git for Windows
**網址：** https://git-scm.com/download/win

**安裝要點：**
- 下載 64-bit 版本
- 編輯器選擇：Nano（對新手友善）
- 其他選項保持預設，一路按 Next

### 2. 驗證安裝成功
開啟 **Git Bash**（黑色終端視窗），輸入：
```bash
git --version
```
顯示版本號就代表安裝成功！

### 3. 設定個人資訊（必做！）
```bash
# 設定你的名字
git config --global user.name "你的名字"

# 設定你的 Email（建議用 GitHub 帳號的 Email）
git config --global user.email "你的email@example.com"
```

### 4. 查看設定
```bash
git config --list
```
確認 `user.name` 和 `user.email` 有正確顯示。

---

## Git 基本指令

### 檔案操作指令

| 指令 | 說明 | 範例 |
|------|------|------|
| `mkdir` | 建立資料夾 | `mkdir my-project` |
| `cd` | 進入資料夾 | `cd my-project` |
| `echo` | 輸出文字 | `echo 'Hello'` |
| `echo > 檔名` | 建立檔案 | `echo 'print("Hi")' > hello.py` |

### Git 核心指令

| 指令 | 說明 | 用途 |
|------|------|------|
| `git init` | 初始化 Repository | 讓資料夾變成 Git 可管理的專案 |
| `git status` | 查看狀態 | 看哪些檔案被修改、追蹤狀態 |
| `git add 檔名` | 加入追蹤 | 把檔案放進「準備區」 |
| `git add .` | 加入所有檔案 | 一次加入所有變更的檔案 |
| `git commit -m "訊息"` | 提交儲存 | 正式記錄到歷史中 |
| `git log` | 查看歷史 | 看所有的 commit 記錄 |
| `git push` | 上傳到遠端 | 把本地的變更推送到 GitHub |
| `git pull` | 下載更新 | 從 GitHub 下載最新版本 |

### GitHub 連接指令

```bash
# 連接遠端 Repository
git remote add origin https://github.com/使用者名稱/專案名稱.git

# 第一次上傳
git push -u origin master
# 或
git push -u origin main

# 之後上傳
git push
```

---

## 完整操作流程

### 🎯 情境一：從零開始建立專案並上傳到 GitHub

#### Step 1: 在電腦上建立專案
```bash
# 1. 建立專案資料夾
mkdir my-project

# 2. 進入資料夾
cd my-project

# 3. 初始化 Git（啟動版本控制）
git init

# 4. 建立一個 Python 檔案
echo 'print("Hello, Git!")' > hello.py

# 5. 查看狀態
git status
# 會看到 hello.py 是 Untracked（未追蹤）
```

#### Step 2: 提交第一次 commit
```bash
# 6. 加入追蹤
git add hello.py

# 7. 查看狀態（檔案應該變綠色）
git status

# 8. 提交（正式儲存）
git commit -m "第一次提交：新增 hello.py"

# 9. 查看歷史記錄
git log
```

#### Step 3: 在 GitHub 建立 Repository
1. 前往 https://github.com
2. 登入帳號
3. 點擊右上角「+」→ 「New repository」
4. 填寫資訊：
   - Repository name: `my-project`
   - Public 或 Private
   - **不要勾選**任何額外選項
5. 點擊「Create repository」

#### Step 4: 連接並上傳
```bash
# 10. 連接遠端（複製 GitHub 頁面上的指令）
git remote add origin https://github.com/你的使用者名稱/my-project.git

# 11. 上傳到 GitHub
git push -u origin master
# 會要求輸入帳號和 Personal Access Token
```

#### Step 5: 確認成功
前往 `https://github.com/你的使用者名稱/my-project`
應該能看到你的 `hello.py` 檔案！

---

### 🔄 情境二：修改程式碼並更新到 GitHub

```bash
# 1. 修改檔案（用任何編輯器改 hello.py）

# 2. 查看變更
git status
# 會顯示 hello.py 被修改（modified）

# 3. 加入準備區
git add hello.py

# 4. 提交變更
git commit -m "修改：更新輸出訊息"

# 5. 上傳到 GitHub
git push
```

---

## 常見問題

### Q1: 什麼時候該 commit？
**答：** 每完成一個小功能或修正一個問題就 commit 一次。

**好的 commit 習慣：**
- 新增功能 → commit
- 修正 bug → commit
- 重構程式碼 → commit

**Commit 訊息範例：**
- ✅ `新增：登入功能`
- ✅ `修正：修復登入錯誤`
- ✅ `更新：改善使用者介面`
- ❌ `update`（太籠統）
- ❌ `aaa`（沒意義）

### Q2: git add 和 git commit 的差別？
```
git add    = 把檔案放進「購物車」（準備區）
git commit = 正式「結帳」（儲存到歷史）
```

**為什麼要分兩步？**
- 有時候你改了 10 個檔案，但只想先儲存其中 3 個
- 可以選擇性地加入想要 commit 的檔案

### Q3: 輸入密碼時為什麼看不到字？
這是 Linux/Unix 系統的安全設計，即使看不到，你的輸入是有效的！
直接輸入完按 Enter 即可。

### Q4: 什麼是 Personal Access Token？
- GitHub 不再允許用密碼直接操作
- Token 是一種更安全的驗證方式
- 就像是「臨時通行證」

**如何建立 Token：**
1. GitHub → Settings → Developer settings
2. Personal access tokens → Tokens (classic)
3. Generate new token
4. 勾選 `repo` 權限
5. 複製 Token（只會顯示一次！）

### Q5: master 和 main 有什麼差別？
- 都是「主分支」的名稱
- `master` 是舊的慣例
- `main` 是新的命名標準
- 功能完全相同，只是名字不同

---

## 重要觀念整理

### 🔄 Git 的三個區域

```
工作區（Working Directory）
     ↓  git add
暫存區（Staging Area）
     ↓  git commit
儲存區（Repository）
     ↓  git push
GitHub（Remote Repository）
```

### 📊 檔案的四種狀態

1. **Untracked（未追蹤）** - 紅色
   - Git 看到檔案但還沒管理
   - 需要用 `git add` 加入追蹤

2. **Staged（已暫存）** - 綠色
   - 檔案在準備區，等待 commit
   - 已經 `git add` 但還沒 `git commit`

3. **Committed（已提交）**
   - 已經正式儲存到 Git 歷史中
   - `git commit` 完成

4. **Modified（已修改）** - 紅色
   - 檔案被修改但還沒 add
   - 需要重新 `git add` 和 `git commit`

### 🎯 標準工作流程

```bash
# 每次修改程式碼後的標準流程：

1. 修改檔案
2. git status          # 確認修改了什麼
3. git add 檔名        # 或 git add . （加入所有）
4. git commit -m "說明" # 提交變更
5. git push            # 上傳到 GitHub

# 簡化版本（一次性操作）
git add . && git commit -m "更新說明" && git push
```

### 💡 最佳實踐

1. **經常 commit**
   - 小步快跑，不要累積太多變更
   - 每個 commit 做一件事

2. **寫清楚的 commit 訊息**
   - 未來的你會感謝現在的你
   - 別人看得懂你做了什麼

3. **每天結束前 push**
   - 備份到雲端
   - 避免本地檔案遺失

4. **開始工作前 pull**
   - 確保本地是最新版本
   - 避免衝突

---

## 🚀 下一步學習

學完基礎後，可以探索：

### 進階主題
- **分支（Branch）**：同時開發多個功能
- **合併（Merge）**：整合不同分支
- **衝突解決（Conflict）**：處理程式碼衝突
- **Pull Request**：參與開源專案
- **.gitignore**：忽略不想追蹤的檔案
- **GitHub Actions**：自動化工作流程

### 實用技巧
- 建立 README.md 美化專案頁面
- 使用 GitHub Pages 架設網站
- 探索別人的開源專案學習
- 建立個人 GitHub Profile

---

## 📖 有用的資源

### 官方文件
- Git 官方文件：https://git-scm.com/doc
- GitHub 指南：https://guides.github.com

### 練習平台
- Learn Git Branching：https://learngitbranching.js.org （互動式學習）
- GitHub Learning Lab：https://lab.github.com

### 常用指令速查表
```bash
# 初始設定
git config --global user.name "名字"
git config --global user.email "email"

# 建立專案
git init
git clone <url>

# 日常操作
git status
git add <file>
git add .
git commit -m "message"
git push
git pull

# 查看資訊
git log
git log --oneline
git diff

# 遠端操作
git remote add origin <url>
git remote -v
git push -u origin master
```

---

## ✅ 檢查清單

完成以下項目，代表你已經掌握 Git/GitHub 基礎：

- [ ] 能解釋 Git 和 GitHub 的差異
- [ ] 能在電腦上安裝並設定 Git
- [ ] 能建立並初始化一個 Repository
- [ ] 理解 git add、commit、push 的作用
- [ ] 能將專案上傳到 GitHub
- [ ] 能修改程式碼並更新到 GitHub
- [ ] 能看懂 git status 的輸出
- [ ] 會寫有意義的 commit 訊息
- [ ] 知道如何查看 commit 歷史
- [ ] 了解 Personal Access Token 的用途

---

## 🎉 結語

恭喜你完成 GitHub 入門學習！

記住：
- **多練習**：實際動手做才能真正學會
- **別害怕犯錯**：Git 可以回到過去，不用怕弄壞
- **多看別人的程式碼**：GitHub 是最大的學習資源庫
- **持續使用**：把 Git 變成日常習慣

**GitHub 使用者名稱：** ShielaC
**第一個專案：** https://github.com/ShielaC/my-first-project

繼續加油！💪

---

*最後更新：2025/10/31*
