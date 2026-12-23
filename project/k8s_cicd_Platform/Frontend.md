# Frontend Development｜前端開發

前端以 **React、TypeScript、Vite** 建立管理介面，將 Registry、OCI Image、Template Version、Project Environment 與非同步部署工作轉換成可操作、可追蹤的管理流程。

> 本文件使用抽象化的功能與資料名稱，不包含實際服務位址、認證資料或環境識別資訊。

[Project Overview｜專案總覽](./README.md) · [Backend Development｜後端開發](./Backend.md)

## Technology Stack｜技術棧

| Technology | Usage |
| --- | --- |
| React | 功能頁面、表單、管理元件與狀態協調 |
| TypeScript | Domain Model、API DTO、Enum、表單與元件型別 |
| Vite | 開發環境、前端建置與環境設定 |
| React Router | Nested Routing、登入／角色保護與功能導覽 |
| Axios | REST API、Session 請求、分頁、預覽及檔案下載 |

## Frontend Architecture｜前端架構

```mermaid
flowchart TD
    B["Browser"] --> A["Authentication Context"]
    A --> R["Router / Route Guards"]
    R --> L["Shared Management Layout"]
    L --> P["Feature Pages"]
    P --> C["Domain and Common Components"]
    P --> API["Typed Domain API Modules"]
    API --> S["Spring Boot REST API"]
    S --> API
    API --> P
```

前端依功能責任分層：

- **Authentication Context / Guards**：統一處理目前登入狀態、角色、Session 失效及受保護頁面。
- **Feature Pages**：管理搜尋、分頁、選取項目、資料載入、操作狀態與錯誤訊息。
- **Domain Components**：封裝 Base Image Selector、Template Version、Project Configuration、Artifact Detail 與 Task Progress。
- **Common Components**：共用確認視窗、狀態標籤、分頁、搜尋及 Loading Feedback。
- **API Layer / Types**：依 Registry、Artifact、Project、Template、Deployment 等領域管理 API 與 TypeScript 型別。

共用管理版型提供功能選單、導覽資訊及主要內容區域。頁面可依登入角色調整功能入口；實際資源權限仍由後端檢查。

## Authentication & Authorization｜登入與權限

前端目前整合組織既有的 SSO 入口與伺服器端 Session，而非由前端自行保存並更新 OAuth Access Token。

```mermaid
sequenceDiagram
    participant U as User
    participant S as SSO
    participant F as React Frontend
    participant B as Backend API
    U->>S: Sign in
    S-->>F: Authenticated entry
    F->>B: Initialize or restore session
    B-->>F: Session and user profile
    F->>B: Same-origin API request
    B-->>F: Authorized response
```

- 進入平台時處理登入交接資訊，並從瀏覽器網址移除登入交接參數。
- 載入使用者資料及角色，利用既有 Session 恢復登入狀態。
- 以 Authentication Guard、Role Guard 及共用選單限制操作入口。
- 收到 Session 失效的回應時清除前端登入狀態，導回原有登入入口；權限不足則顯示對應訊息。
- 前端角色與 API 可用性由共用 Type 定義；不將隱藏按鈕視為真正的資源授權。

> 早期版本曾使用 Keycloak、OAuth 2.0／OpenID Connect、PKCE 與 Token Refresh；現行版本已改為既有 SSO／Session 整合。

## Registry & Artifact Explorer｜Registry 與映像管理

| Module | Functions |
| --- | --- |
| Registry | Registry 查詢、設定、啟停及來源／目標 Relation 管理 |
| Image Whitelist | 管理受控 Image、外部來源、目標 Registry、版本及 Base Image 可選用狀態 |
| Artifact Explorer | 依 Registry、Repository、Tag 瀏覽版本，顯示 Digest、平台架構及遠端狀態 |
| Remote Association | 查詢遠端既有映像、建立版本關聯及解除關聯 |
| Integrity Information | 顯示來源校驗資訊、已記錄目標 Digest、遠端查核 Digest 與異常狀態 |

同一映像可關聯不同目的地，例如 Harbor 與 Google Artifact Registry。畫面依目的地呈現狀態與可用操作，使同一 Tag 在不同 Registry 的關聯及同步結果不會混為一筆。

映像建立與同步時，由後端解析來源及可用 OS／Architecture；前端動態呈現平台選擇與目的地選項。來源映像與目的地路徑分開展示，版本及平台資訊以後端回傳結果為準。

## Artifact Push Tasks｜映像推送任務

推送任務頁面提供單筆與批次操作、傳輸進度、中斷／繼續、失敗重試和詳細紀錄。

```mermaid
flowchart TD
    A["Select image and target"] --> Q["Add to push queue"]
    Q --> S["Start single / batch push"]
    S --> V["Backend preflight"]
    V -->|Confirmation needed| C{"Confirm overwrite?"}
    C -->|Cancel| Q
    C -->|Confirm| T["Transfer"]
    V -->|Ready| T
    V -->|Blocked| B["Show reason; do not start"]
    T --> P["Progress"]
    P -->|Interrupt| I["Interrupted"]
    I --> S
    P -->|Success / Failure| H["Task and push log"]
```

| State | User Interface |
| --- | --- |
| Waiting | 可執行或刪除任務 |
| Running | 顯示 Layer 數量、位元組傳輸進度；發布 Tag 前可中斷 |
| Interrupted | 可繼續推送或刪除任務 |
| Success | 顯示結果及執行資訊 |
| Failed | 顯示失敗原因與重試入口 |

- 將「加入推送清單」與「實際推送」分開；同名 Tag 並不直接阻止建立更新任務。
- 推送時依後端回傳結果呈現覆蓋確認；取消後保留任務，使用中的映像不得透過確認視窗繞過保護。
- 批次派送的已啟動、未啟動與取消項目分別呈現；「已啟動」不等同於「推送成功」。
- 透過狀態重新查詢呈現背景任務進度，並以持久化 Push Log 提供結果與失敗診斷。

## Kubernetes Image Management｜映像生命週期管理

管理介面整合四類資訊：

| Category | UI Functions |
| --- | --- |
| External Version Updates | 顯示外部 Registry 版本更新，可將單筆或批次更新加入推送清單；回饋新加入、已在清單及失敗數量 |
| Internal Version Comparison | 比對 Workload、Project Base Image 與平台管理版本，呈現不同使用關係及更新資訊 |
| Cleanup Candidates | 查看舊版本、未使用或已停用映像，以及各目標的可清理狀態 |
| Image Integrity | 呈現遠端遺失、未關聯、孤兒版本及無法確認等查核結果，提供受保護的補推送、建立關聯或清理操作 |

Kubernetes 查詢、Digest 比對、遠端存在性判定與使用保護由後端負責。前端提供搜尋、篩選、狀態及確認流程，避免把未知或查詢失敗誤呈現為可安全刪除。

## Template & Project Configuration｜模板與專案設定

### Template Management｜模板管理

管理 Helm、Dockerfile 與 Shell 的公共模板及版本，並支援 Project 自訂模板、內容預覽與下載。不同模板類型保留各自適用的欄位與驗證流程。

### Project Management｜Project 管理

- Project Group 與 Project 導覽、會員及管理權限。
- 支援一般專案與多模組 Project Hierarchy。
- 管理 Project Files、Template Version、Base Image 與其他部署所需資源。

### Multi-environment Configuration｜多環境設定

```mermaid
flowchart TD
    P["Project"] --> E{"Target Environment"}
    E --> DEV["DEV"]
    E --> UAT["UAT"]
    E --> PROD["PROD"]
    DEV --> C["Selected Configuration"]
    UAT --> C
    PROD --> C
    C --> T["Template and Version"]
    C --> V["Values"]
    C --> F["Project Files / Base Image"]
    T --> PRE["Backend Preview"]
    V --> PRE
    F --> PRE
```

DEV、UAT、PROD 各自保留設定。當 Template、Version 或上游選擇變更時，介面重新取得相依資料並清除已不適用的選項。

Values 可以依目前選擇的環境及 Helm／Dockerfile／Shell 類型編碼匯出，或在匯入前由後端預覽與驗證；不將三個環境或三種模板一次合併覆蓋。

## Deployment Preview & Package Generation｜部署預覽與套件產生

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend
    U->>F: Select environment and configuration
    F->>B: Request rendered asset preview
    B-->>F: Rendered Helm / Dockerfile / Shell
    U->>F: Generate package
    F->>B: Create deployment task
    B-->>F: Deployment record
    loop Background status refresh
        F->>B: Query deployment result
        B-->>F: Running / Success / Failed
    end
    U->>F: Download successful package
```

前端顯示後端實際渲染的部署資產，不在瀏覽器中重複實作產檔規則。產生套件後，以 Deployment Record 追蹤執行環境、時間、狀態及錯誤資訊，完成後提供下載。

## Shared Interaction Patterns｜共用互動流程

- 統一 List、Detail、Pagination、Search、Dialog、Status Badge 及 Error Feedback。
- 依頁面、單筆操作、表單與背景任務提供適當的 Loading 狀態，避免重複提交。
- 整合 JSON、分頁資料、純文字預覽與 Blob Download 等 API 回傳格式。
- 異動完成後重新取得受影響的列表與細節；背景任務以後端狀態為準。
