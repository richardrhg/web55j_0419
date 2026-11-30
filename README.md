# 第 55 屆全國技能競賽網頁技術職類練習教材

本 repository 為第 55 屆全國技能競賽網頁技術職類（分區賽）的練習教材，主要用於教學與訓練學生參加全國技能競賽。

---

## 📋 競賽資訊

- **屆次**：第 55 屆全國技能競賽
- **職類**：網頁技術（Web Technologies）
- **競賽階段**：分區賽練習
- **競賽日期**：2025年3月24日至3月29日（114年）
  - 北區青年組：3月27日（四）
  - 分區賽代碼：0419（根據檔案日期推測）

---

## 📁 專案結構

```
web55j_0419/
├── index.html          # 前台登入頁面（表單 AJAX 練習）
├── admin.html          # 後台管理頁面（使用者 CRUD 管理）
├── form.php            # PHP 後端 API（處理登入與資料操作）
├── web55j.sql          # MySQL 資料庫結構與初始資料
├── bootstrap.css       # Bootstrap 4.x CSS 框架
├── bootstrap.js        # Bootstrap 4.x JavaScript
└── README.md           # 本說明文件
```

---

## 🎯 專案內容

本專案為「表單 AJAX 與後台管理系統」練習，涵蓋以下技術主題：

### 1. 前台登入頁面（`index.html`）
- **技術重點**：
  - 使用 jQuery 實作 AJAX 表單提交
  - 防止表單預設跳頁行為（`preventDefault`）
  - 動態錯誤訊息顯示/隱藏
  - POST 請求與後端 API 整合
  - CSS Flexbox 與 Bootstrap 版面配置
  
- **功能**：
  - 使用者名稱與密碼輸入
  - AJAX 登入驗證
  - 錯誤訊息顯示（帳號/密碼錯誤）
  - 登入成功後導向後台管理頁面
  - 裝飾性 CSS 動畫元素（藍色圓圈與線條）

### 2. 後台管理頁面（`admin.html`）
- **技術重點**：
  - 使用者 CRUD（新增、讀取、更新、刪除）操作
  - jQuery AJAX 與 RESTful API 整合
  - Bootstrap Modal 視窗操作
  - 動態 HTML 表格渲染
  - 資料狀態管理（新增/編輯模式切換）
  
- **功能**：
  - 使用者列表顯示（表格呈現）
  - 新增使用者（Modal 視窗）
  - 編輯使用者資料
  - 刪除使用者
  - 即時資料更新
  - 使用者名稱重複檢查

### 3. 後端 API（`form.php`）
- **技術重點**：
  - PHP PDO 資料庫連線
  - RESTful API 路由設計（`$_GET["do"]`）
  - SQL 查詢與資料操作
  - JSON 格式資料回傳
  - 基本資料驗證
  
- **API 端點**：
  - `?do=login` - 使用者登入驗證
  - `?do=users` - 取得所有使用者列表
  - `?do=create` - 新增使用者
  - `?do=edit` - 更新使用者資料
  - `?do=del_user&id={id}` - 刪除指定使用者
  - `?do=logout` - 登出（尚未實作）

### 4. 資料庫結構（`web55j.sql`）
- **資料表**：`users`
- **欄位結構**：
  ```sql
  id (INT, PRIMARY KEY, AUTO_INCREMENT)
  username (TEXT)
  password (TEXT)
  ```
- **初始資料**：
  - `asfasf` / `asf`
  - `user` / `12312321`
  - `admin_1` / `1234`

---

## 🛠️ 技術堆疊

### 前端技術
- **HTML5** - 語意化標籤結構
- **CSS3** - Flexbox 佈局、CSS 變形（`transform`）
- **Bootstrap 4.x** - RWD 框架與元件
- **jQuery 3.7.1** - DOM 操作與 AJAX 請求

### 後端技術
- **PHP** - 伺服器端腳本語言
- **MySQL** - 關聯式資料庫
- **PDO (PHP Data Objects)** - 資料庫抽象層

### 開發工具
- **XAMPP** - 本地開發環境（Apache + MySQL + PHP）
- **phpMyAdmin** - 資料庫管理介面

---

## 🚀 本地執行方式

### 環境需求
- **XAMPP** 或其他 PHP + MySQL 環境
- **PHP 版本**：7.4 或以上
- **MySQL 版本**：5.7 或以上

### 安裝步驟

#### 1. 啟動 XAMPP
```bash
# 啟動 Apache 與 MySQL 服務
# 或透過 XAMPP Control Panel 啟動
```

#### 2. 匯入資料庫
1. 開啟 phpMyAdmin（http://localhost/phpmyadmin）
2. 建立新資料庫 `web55j`（Collation: `utf8mb4_general_ci`）
3. 匯入 `web55j.sql` 檔案

**指令列方式**：
```bash
# 透過命令列匯入（需先建立資料庫）
mysql -u root -p web55j < web55j.sql
```

#### 3. 設定資料庫連線
確認 `form.php` 中的資料庫連線設定：
```php
$pdo = new PDO(
    "mysql:host=localhost;dbname=web55j;charset=utf8",
    "root",      // 使用者名稱（預設為 root）
    ""           // 密碼（預設為空，或改為 "1234"）
);
```

**⚠️ 注意**：檔案中密碼設為 `"1234"`，若您的 MySQL root 密碼為空，請改為 `""`。

#### 4. 部署檔案
將專案檔案放置於 XAMPP 的 `htdocs` 目錄下：
```bash
# Windows
C:\xampp\htdocs\web55j_0419\

# macOS / Linux
/Applications/XAMPP/htdocs/web55j_0419/
或
/opt/lampp/htdocs/web55j_0419/
```

#### 5. 開啟瀏覽器
訪問以下網址：
- **前台登入頁**：http://localhost/web55j_0419/index.html
- **後台管理頁**：http://localhost/web55j_0419/admin.html

---

## 🧪 測試帳號

資料庫內建測試帳號（`users` 資料表）：

| 使用者名稱 | 密碼 | 說明 |
|----------|------|------|
| `asfasf` | `asf` | 測試帳號 1 |
| `user` | `12312321` | 測試帳號 2 |
| `admin_1` | `1234` | 管理員帳號 |

> **提示**：登入頁面沒有實際的帳號驗證邏輯，任何帳號都會導向後台（僅展示 AJAX 練習）。實際驗證邏輯需自行實作。

---

## 📚 學習重點

### 競賽技能對應

本專案練習對應第 55 屆網頁技術職類以下技能項目：

#### ✅ 已涵蓋技能
1. **HTML/CSS 版面設計** - Bootstrap Grid、Flexbox 佈局
2. **客戶端程式設計** - jQuery、AJAX、表單驗證
3. **伺服器端程式設計** - PHP、API 路由
4. **資料庫操作** - MySQL CRUD、PDO、SQL 查詢
5. **前後端整合** - JSON 資料交換、RESTful API

#### ⚠️ 需加強項目（競賽要求）
1. **登入驗證與 Session 管理** - 目前無 Session 狀態管理
2. **資料驗證與錯誤處理** - 缺少完整的輸入驗證
3. **SQL Injection 防護** - 目前使用字串拼接，應改用 Prepared Statements
4. **RWD 響應式設計** - 未針對行動裝置優化
5. **圖形驗證碼功能** - 競賽常見要求（本專案未實作）

---

## 🔒 安全性注意事項

**⚠️ 本專案為教學練習用途，包含以下安全性問題，不適合直接用於正式環境：**

1. **SQL Injection 漏洞**：
   ```php
   // ❌ 危險寫法（目前使用）
   $user = $pdo->query("select * from users where `username`='$username'")->fetch();
   
   // ✅ 建議改用 Prepared Statements
   $stmt = $pdo->prepare("SELECT * FROM users WHERE username = ?");
   $stmt->execute([$username]);
   $user = $stmt->fetch();
   ```

2. **密碼明文儲存**：
   - 目前密碼以明文儲存於資料庫
   - 建議使用 `password_hash()` 與 `password_verify()` 加密

3. **缺少 CSRF 保護**：
   - 表單未實作 CSRF Token

4. **缺少 XSS 防護**：
   - 使用者輸入未經過濾直接輸出

5. **Session 未實作**：
   - 無登入狀態管理，任何人都可直接訪問後台

---

## 📖 官方試題資源

### 全國賽試題（官方公開）

勞動部勞動力發展署技能檢定中心已公告第 55 屆全國技能競賽試題：

- **官方頁面**：[第55屆全國技能競賽賽前公告試題資料](https://www.wdasec.gov.tw/News_Content.aspx?n=BE1CD914D1A8176B&s=5981855C5A245053&sms=FDDD385F34312990)
- **下載項目**：
  - `55-17網頁技術.zip`（青年組）- 可至官網下載
  - `55-J17網頁技術.zip`（青少年組）- ✅ **已收錄於本 repository**
- **公告時間**：114年4月10日起陸續公告
- **更新期限**：至 5月31日前

### 本 Repository 已收錄試題

**路徑**：`試題/55屆全國賽-J17/`

已下載並收錄第 55 屆全國技能競賽青少年組（J17）網頁技術職類試題：

| 檔案名稱 | 說明 | 格式 |
|---------|------|------|
| `表件04-競賽試題及說明_ok.pdf` | **完整競賽試題與評分標準**（主要試題） | PDF |
| `J17網頁技術_競賽項目活動時程報表.pdf` | 競賽時間表與流程 | PDF |
| `表件05-注意事項與競賽日程表_ok.doc` | 競賽注意事項與詳細日程 | DOC |
| `表件08-材料表_OK.docx` | 競賽提供材料清單 | DOCX |
| `表件09-場地設備準備表_V2.pdf` | 競賽場地與設備規格 | PDF |
| `表件10-選手自備工具表_OK.doc` | 選手可攜帶工具清單 | DOC |

**檔案來源**：勞動部勞動力發展署技能檢定中心  
**下載日期**：2026年11月30日  
**原始檔案**：`55-J17網頁技術.zip`（682KB）

### 分區賽試題

**重要說明**：分區賽試題為保密性試題，官方不對外完整公開。

- **可取得資訊**：
  - ✅ 競賽簡章（含技能範圍說明）
  - ✅ 部分公開試題內容（參賽者整理）
  - ❌ 完整試題檔案（非公開）

- **相關連結**：
  - [55屆分區網頁技術試題整理（HackMD）](https://hackmd.io/@RD3X8rDdRoiotfhNpi1KQA/H16G-knhgx) - 參賽者整理的題目概要
  - [第 55 屆北區分區賽簡章](https://ws.wda.gov.tw/Download.ashx?n=44CQ5YyX5Y2A44CR56ysNTXlsYblhajlnIvmioDog73nq7bos73liIbljYDmioDog73nq7bos73nsKHnq6AucGRm&u=LzAwMS9VcGxvYWQvMzMxL3JlbGZpbGUvMTAyNDgvMTc1NzU1LzJlZTA5MTEzLTI0MGMtNDQ4Ny04YzRmLTAzYTEzMjllN2U3ZS5wZGY%3D)
  - [第 55 屆南區分區賽簡章](https://ws.wda.gov.tw/Download.ashx?n=4piF56ysNTXlsYblhajlnIvmioDog73nq7bos73ljZfljYDliIbljYDmioDog73nq7bos73nsKHnq6AoMTEzMTIxMueJiCkucGRm&u=LzAwMS9VcGxvYWQvMzExL3JlbGZpbGUvOTM3Mi8xNzYxNjMvMjg0NDkzMzMtOGQ2Yi00ODVhLWE2ZjEtYzZiZjAzNDhmMjBmLnBkZg%3D%3D)

**詳細試題資訊請參閱**：
- [試題/試題說明.md](試題/試題說明.md) - 官方試題來源與申請方式
- [試題/55屆全國賽-J17/](試題/55屆全國賽-J17/) - 已下載的青少年組試題檔案

---

## 🔗 相關連結

### 官方網站
- [勞動部勞動力發展署技能檢定中心](https://www.wdasec.gov.tw/)
- [技能競賽主題網站](https://worldskillstw.wdasec.gov.tw/)
- [全國技能競賽簡章與辦法](https://www.wdasec.gov.tw/Content_List.aspx?n=AEDF927C644D9234)

### 競賽資訊
- [第 55 屆全國技能競賽計畫](https://ws.wda.gov.tw/Download.ashx?n=MTE05bm05bqm5YWo5ZyL5oqA6IO956u26LO96KiI55WrKOaguOWumuWFrOWRiueJiCkucGRm&u=LzAwMS9VcGxvYWQvMzMxL3JlbGZpbGUvMTAyNDgvMTc1NTExLzRmYTJlMWRjLWExZWItNDI5Zi05YWZhLTAzOGZlMmNlMjJjMS5wZGY%3D)
- [技能競賽歷屆試題申請](https://www.wdasec.gov.tw/) - 聯絡 angelchien18@wda.gov.tw

### 技術參考
- [PHP 官方文件](https://www.php.net/manual/zh/)
- [MySQL 官方文件](https://dev.mysql.com/doc/)
- [Bootstrap 4 Documentation](https://getbootstrap.com/docs/4.6/)
- [jQuery API Documentation](https://api.jquery.com/)

---

## 📝 授權與使用說明

- 本專案為教學練習用途，僅供學習與訓練參考
- 試題相關內容版權屬於勞動部勞動力發展署技能檢定中心
- 程式碼部分可自由使用，但請勿直接用於正式環境

---

## 👥 貢獻與反饋

如發現程式錯誤或有改進建議，歡迎提交 Issue 或 Pull Request。

---

**最後更新**：2026年11月30日  
**資料來源取得時間**：2026年11月30日
