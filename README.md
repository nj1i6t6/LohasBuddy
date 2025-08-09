# 樂活學伴平台（LohasBuddy）

本專案依照《樂活學伴平台研究與分析》文件，從零建立一個以 50+ 熟齡族群為核心，結合「無壓力學習」與「安全社交 O2O」的整合平台初始實作。此為 MVP + 架構雛型，涵蓋：

- 後端：使用 Node.js + TypeScript (NestJS 風格自製輕量) 提供 API（使用者、認證團長、課程、活動、評價、平安通報、檢舉、VIP 會員、支付/訂單、推薦、B2B 套件）。
- 前端：React + Vite + TypeScript + Chakra UI（可及性 + 高對比 + 大字體）
- 資料庫：PostgreSQL（可擴充 JSONB 與全文檢索），Prisma 做 schema 定義。
- 基礎功能以模組方式拆分，支援權限、審核、事件與通知。
- 安全與信任機制：實名/手機驗證（模擬 OTP 流程）、雙向評價、活動平安通報、檢舉與黑名單、活動保險欄位、日誌追蹤。
- O2O 流程：線上瀏覽 -> 報名/支付 -> 線下出席 -> 平安通報 -> 評價閉環。
- 賦能「認證團長」：活動管理工具、限制 & 配額、聲譽指標。
- 推薦與成長：推薦碼 / 雙向獎勵、VIP 會員權益。
- B2B：企業帳號、批次匯入員工、企業方案授權、匿名化活躍報告雛型。

> 本版本著重清晰架構、可擴充性與關鍵資料模型，未深度實作影音串流或第三方金流（以介面與假資料模擬，方便後續接 Stripe / LINE Pay / NewebPay）。

## 目錄結構

```
backend/        後端程式碼 (API, Prisma, 模組)
frontend/       前端 React 應用 (學習/活動/評價/團長後台)
infrastructure/ IaC 與部署樣板 (Docker Compose, env 範例)
```

## 主要領域模型 Domain 概述

- User（含熟齡使用者、子女代理、企業管理者、團長 Captain、系統管理員）
- Profile（擴充個人屬性：角色旗標、KYC 狀態、偏好、無障礙設定）
- CaptainApplication（團長認證流程 + 審核狀態與動機問答）
- Course / CourseModule（短影片、字幕、多語、播放速度記錄）
- LearningPath（學習路徑：線性節點 + 完成追蹤）
- Activity（線上下活動：型別 official / captain / partner）
- ActivityAttendance（報名、出席、平安通報紀錄）
- SafetyPing（平安通報事件：arrive / leave / emergency）
- Rating（雙向評價：活動後 window）
- Report（檢舉：對 User 或 Activity）
- BlacklistEntry（黑名單）
- Recommendation / Referral（推薦碼與兌獎狀態）
- Subscription / Membership (VIP 訂閱) 
- Order / Payment (抽成、票券、課程、訂閱統一訂單表) 
- Enterprise / EnterpriseUser (B2B) 
- InsightAggregate（匿名化活躍度彙總）
- Notification（系統通知、OTP、Email/SMS 模擬）
- AuditLog（關鍵動作審計）

## 核心使用流程（範例）

1. 註冊（手機 OTP -> 建立 User -> 設定角色/偏好 -> 完成 KYC 選填）
2. 探索學習：瀏覽課程 -> 播放短模組 -> 路徑進度自動更新
3. 報名活動：活動詳情 -> 3 步驟 (報名 -> 確認 -> 支付模擬) -> 取得票券
4. 線下參與：抵達點擊「我已平安抵達」-> SafetyPing 通知緊急聯絡人（模擬）
5. 活動結束：點擊「安全離開」-> 進入評價窗口 -> 團長/參與者互評
6. 團長後台：申請 -> 審核 -> 發佈活動 -> 管理報名/出席 -> 檢視聲譽指標
7. 檢舉：填寫理由 -> 工作流程（接收 / 審核 / 裁決 / 回覆）
8. 推薦：分享推薦碼 -> 新用戶完成首次付費 -> 雙方領取折扣券
9. B2B：企業 HR 上傳員工 -> 指派預備退休方案 -> 生成匿名活躍報告

## 快速啟動 (MVP Demo)

### 需求
- Node.js 20+
- Docker (啟動 Postgres)

### 步驟
1. 建立環境檔：`cp infrastructure/.env.example backend/.env`
2. 啟動資料庫：`docker compose up -d db`
3. 產生 Prisma：`cd backend && npm install && npx prisma migrate dev`
4. 啟動 API：`npm run dev`
5. 啟動前端：`cd ../frontend && npm install && npm run dev`

（指令實際文件稍後補充，Windows PowerShell 可直接執行）

### PowerShell Smoke 測試範例
```powershell
# 1. 申請 OTP
Invoke-RestMethod -Method POST -Uri http://localhost:3000/auth/otp/request -Body (@{phone='0912345678'}|ConvertTo-Json) -ContentType 'application/json'
# 2. 從後端 console 取得六位碼 (假設 123456)
$login = Invoke-RestMethod -Method POST -Uri http://localhost:3000/auth/otp/verify -Body (@{phone='0912345678';code='123456'}|ConvertTo-Json) -ContentType 'application/json'
$token = 'Bearer ' + $login.token
# 3. 建立活動
Invoke-RestMethod -Method POST -Uri http://localhost:3000/activities -Headers @{Authorization=$token} -Body (@{title='公園健走';description='60 分鐘慢走';startTime=(Get-Date).AddHours(2).ToString('o');endTime=(Get-Date).AddHours(3).ToString('o');location='社區公園';capacity=30}|ConvertTo-Json) -ContentType 'application/json'
# 4. 查看活動列表
Invoke-RestMethod http://localhost:3000/activities
```

## 後續擴充建議
- 串接真實 SMS/Email 服務（Twilio / AWS SNS）
- 真實金流（LINE Pay / NewebPay / Stripe）
- 影片串流（HLS + DRM）與自動字幕轉碼
- 行為分析與個人化推薦（向量搜尋）
- 穿戴裝置 API 整合（HealthKit / Google Fit / Garmin）
- 企業風險/健康匿名儀表板強化

## 授權
MIT（可後續依商業策略調整）
