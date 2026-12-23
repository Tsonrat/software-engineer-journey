# Backend Development｜後端開發

後端以 **Java、Spring Boot 與 MySQL** 建立，提供 REST API、權限管理、映像生命週期、Registry 整合、Template／Project Configuration、部署資產渲染與非同步 Package Generation。

> 本文件僅描述抽象化領域與工作流程，不包含實際 API 路徑、Database Schema、Credential、內部服務位址、資源識別資訊或部署腳本內容。

[Project Overview｜專案總覽](./README.md) · [Frontend Development｜前端開發](./Frontend.md)

## Technology Stack｜技術棧

| Area | Technologies |
| --- | --- |
| Application | Java, Spring Boot, REST API |
| Security | Spring Security, SSO / Token and Session Integration, RBAC |
| Persistence | Spring Data JPA, MySQL, Database Transactions |
| Storage | File-based Storage, Shared Storage, Persistent Cache |
| Container and Registry | OCI / Docker Registry API, Harbor, Google Artifact Registry |
| Kubernetes and Deployment | Kubernetes Java Client, Helm, Docker, Shell |
| Background Processing | Async Tasks, Scheduling, Database-backed Task State and Locks |
| Quality | SonarQube Static Analysis |

## Backend Architecture｜後端架構

```mermaid
flowchart TD
    F["React Management Frontend"] --> A["Authentication and Authorization"]
    A --> API["REST Controllers"]
    API --> M["Member and Project Access"]
    API --> P["Project / Environment Configuration"]
    API --> T["Template and Version"]
    API --> I["Artifact / Registry / Push Tasks"]
    API --> D["Deployment Packaging"]
    P --> T
    P --> I
    D --> P
    D --> T
    M --> DB["MySQL"]
    P --> DB
    T --> DB
    I --> DB
    D --> DB
    T --> FS["File Storage"]
    D --> FS
    I --> R["OCI Registries"]
    I --> K["Kubernetes API"]
    C["Scheduled Checks"] --> I
```

| Layer | Responsibility |
| --- | --- |
| Controller / DTO | HTTP 請求與回應、基本資料驗證及跨層資料契約 |
| Domain Services | 設定解析、狀態轉換、資源使用關係與外部系統操作協調 |
| Repository / Persistence | 可持久化的領域資料、交易、鎖定與查詢 |
| Integration | Registry、Kubernetes API、來源校驗及檔案儲存 |
| Background Jobs | 推送、部署打包、定期檢查、重試與紀錄清理 |

## Authentication & Project Access｜登入與資源授權

現行系統接收既有組織 SSO 的登入身分與 Session，透過 Spring Security 將群組資訊映射成平台角色，並在後端執行功能權限及 Project 資源存取檢查。

```mermaid
flowchart LR
    S["SSO identity and session"] --> R["Platform role mapping"]
    R --> F["Feature authorization"]
    R --> M["Member information"]
    M --> P["Project membership"]
    F --> V["API permission"]
    P --> V
```

平台角色包含系統管理者、系統維護人員、專案管理者及一般使用者。功能權限與 Project Membership 分別控制可執行的操作與可存取資源範圍；前端選單不是安全邊界。

早期版本使用 Keycloak、OIDC、JWT 與 Spring Security Resource Server，後續將登入流程調整為組織原有 SSO／Session 機制，仍保留平台本身的 Member、Role 與 Project Access 模型。

## Artifact & Registry Management｜映像與 Registry 整合

### Domain Model｜版本與目標關聯

```mermaid
erDiagram
    SOURCE_REGISTRY ||--o{ REGISTRY_RELATION : "source"
    TARGET_REGISTRY ||--o{ REGISTRY_RELATION : "destination"
    SOURCE_REGISTRY ||--o{ ARTIFACT : "origin"
    ARTIFACT ||--o{ ARTIFACT_VERSION : "has"
    ARTIFACT_VERSION ||--o{ VERSION_TARGET : "sync status"
    REGISTRY_RELATION ||--o{ VERSION_TARGET : "route"
    VERSION_TARGET ||--o{ PLATFORM_MANIFEST : "contains"
    ARTIFACT ||--o{ PUSH_TASK : "queued for"
    REGISTRY_RELATION ||--o{ PUSH_TASK : "destination"
```

此圖為概念模型，非實際資料庫結構。平台分開管理：

- **Artifact**：受管理的來源映像與白名單設定。
- **Artifact Version**：Tag、來源 Digest 與版本資訊；同名 Tag 可能指向更新後內容。
- **Registry Relation**：來源 Registry 與目標 Registry 的路徑／專案關聯；同一來源可對應多個目的地。
- **Version Target**：同一版本在各目標的存在狀態、啟停、Digest 與平台資訊。
- **Push Task / History**：待執行工作與已完成操作的可追蹤紀錄。

### Registry Integration｜外部來源與目標

支援符合既有連線與認證設定的外部 OCI Registry 來源，以及 Harbor／Google Artifact Registry 目標。

| Capability | Description |
| --- | --- |
| Registry Relation | 依目標服務類型解析目標 Repository、關聯路徑及認證方式 |
| Remote Discovery | 查詢遠端 Repository、Tag、Manifest、Platform 與 Digest |
| Image Synchronization | 從來源解析 Manifest／Index、選擇平台、複製 Blob 與 Manifest，最後發布目標 Tag |
| Existing Image Association | 將遠端既有版本建立管理關聯；保留來源 Digest 與目標 Digest 的差別 |
| TAR Import | 提供對支援格式的映像封存檔解析、Blob／Manifest 驗證及上傳流程 |
| Registry Cleanup | 清理指定 Tag 或映像；確認不再需要的空目標專案／Repository 才進一步清理 |

遠端查詢依不同 Registry 適配認證、分頁、Manifest 與 metadata 取得方式。未能完成遠端查詢的情況會保留為未知，而不是假設不存在。

### Digest & Integrity｜摘要值與完整性

Tag 是可讀的版本名稱，Digest 則用於描述具體 Manifest 內容。同一 Tag 在不同時間可能有不同 Digest；選擇部分平台重新組合 Manifest List 時，來源與目標 Index Digest 也可能不同。

| Digest / Metadata | Purpose |
| --- | --- |
| Source Manifest Digest | 來源在建立任務時解析出的內容識別，執行時重新校核 |
| Target Manifest Digest | 成功推送或已確認遠端關聯的目標內容識別 |
| Platform Manifest Digest | 個別 OS／Architecture 的映像內容識別 |
| Remote Inspection Digest | 目前 Registry 查核回傳的內容識別 |
| Expected SHA-256 Checksum | 可選用的外部來源完整性驗證資料 |

對有設定來源校驗的 Artifact，在產生 Registry 推送副作用前比對預期 SHA-256 與實際來源內容，並記錄成功／失敗。實際推送後重新查詢目標 Tag；確認遠端結果後才提交版本與目標平台資料。

## Artifact Push Task｜推送任務與併發控制

```mermaid
flowchart TD
    Q["Create / edit task"] --> SRC["Resolve source content"]
    SRC --> P["Pending"]
    P --> CHECK["Preflight: target and usage"]
    CHECK -->|Ready or approved| CLAIM["Claim task / lock"]
    CHECK -->|Confirmation required| W["Await user decision"]
    W --> CHECK
    CHECK -->|Unsafe or unknown| BLOCK["Do not start"]
    CLAIM --> TR["Stream missing layers"]
    TR -->|Interrupt| I["Interrupted"]
    I --> CHECK
    TR --> PRE["Recheck target and usage"]
    PRE --> PUB["Publish target tag"]
    PUB --> VER["Verify target manifest"]
    VER --> DB["Persist version and success"]
    TR -->|Failure| F["Failed / retry"]
    PRE -->|Conflict or failure| F
    VER -->|Verification failure| F
    F --> CHECK
```

### Queue & Push Execution｜清單與實際執行

- 建立任務時解析來源及選定平台，不因已存在 Tag 或歷史 Digest 不同而拒絕加入。
- 防止相同 Registry Host、Repository 與 Tag 的有效任務重複執行；不同 Tag 屬於不同目標。
- 實際推送前檢查來源、目的地、遠端 Tag 內容、人工覆蓋確認與使用狀態。
- 同 Tag 且內容不同時可直接更新；相同內容或無法確認 Digest／內容時，需經使用者覆蓋確認。
- 若目標正在使用、使用狀態不明、遠端狀態不明或確認後目標已改變，不進行覆蓋。
- 發布 Tag 前再檢查目標與使用關係；不以刪除舊 Tag 作為更新的前置步驟。

### Transfer & Recovery｜傳輸與任務恢復

推送透過 Registry API 複製缺少的 Blob 與選定平台 Manifest，回報 Layer／Bytes 進度。當目標 Blob 已存在時可避免不必要的重傳。

任務支援等待中、執行中、已中斷、成功與失敗狀態。中斷後可繼續推送，並檢查遠端已存在的 Layer；這不等同保證任一 Layer 的位元組級斷點續傳。

使用資料庫任務狀態、短交易及任務執行鎖協調併發。推送時間可能較長，因此不將整個遠端傳輸放入單一持續的資料庫交易。排程可處理符合條件的失敗重試、異常執行中的任務及已完成任務整理；需要人工確認的覆蓋不可由自動重試代替。

Task、Push Log、Checksum Verification Record 與版本資料保存不同生命週期的資訊。更新失敗或無法驗證時不將原本成功的目標任意標記成新版本。

## Image Lifecycle & Kubernetes Usage｜映像生命週期與使用關係

### Version Checks｜版本檢查

平台提供外部映像更新檢查、內部使用版本比較與映像完整性查核，並可依設定定期執行。

- 外部 Registry 依可用 API、Tag 規則、Digest 與 Build Date 選擇更新候選；處理大量 Tag 的分頁查詢與快取。
- 可將更新通知直接建立為推送任務，已存在有效任務則不重複建立。
- 比對 Kubernetes Workload 目前使用版本及 Project Base Image。
- 來源與目標 Build Date 查詢使用以 Registry／Repository／Digest 等資訊為基準的快取，並支援檔案持久化與重啟後載入；避免反覆解析相同 Manifest。

### Remote Integrity Inspection｜遠端完整性檢查

| Local Association | Remote Image | Result |
| --- | --- | --- |
| Exists | Exists | 正常 |
| Exists | Confirmed absent | 遺失版本，可評估重新推送 |
| Does not exist | Exists | 尚未關聯，可建立版本關聯 |
| Does not exist | Confirmed absent | 孤兒資料，可評估清理 |
| Any | Inspection failed | 無法確認，不視為可清理 |

### Kubernetes Usage Scan｜K8s 映像使用掃描

```mermaid
flowchart LR
    K["Kubernetes Pods"] --> C["Declared image and runtime image ID"]
    W["Managed image versions and target digests"] --> M["Version matching"]
    C --> M
    M --> U["Usage records"]
    P["Project Base Image selections"] --> U
    U --> A["Version comparison"]
    U --> S["Overwrite / delete protection"]
```

掃描 Kubernetes Pod 中一般、Init 與 Ephemeral Container 的映像資訊，依 Repository、Tag 及 Runtime Digest 等資料對照已管理版本與目標平台。掃描結果建立使用關係，並用於舊版本檢查、清理候選與覆蓋／刪除保護。

操作前可重新讀取 Kubernetes 與目標 Registry 狀態；若掃描不完整或無法確定使用關係，保留相關資料，不假設映像未被使用。

## Template & Project Domain｜模板與專案領域模型

### Template Versioning｜模板版本管理

管理公共與 Project 自訂 Helm、Dockerfile、Shell Template，支援上傳、版本化、內容預覽與選用。公共與專案自訂來源分開管理；仍被選用的模板版本保留使用保護。

### Project Group & Multi-module｜專案組織與多模組結構

Project Group 提供專案組織與管理邊界，Project Hierarchy 表示多模組的父子關係與部署聚合結構。後端檢查 Project Access、啟停狀態、階層與資源相依，避免不合法的父子關係、路徑及刪除操作。

### Environment Configuration｜多環境配置

```mermaid
flowchart TD
    P["Project"] --> E{"Select environment"}
    E --> D["DEV Configuration"]
    E --> U["UAT Configuration"]
    E --> R["PROD Configuration"]
    D --> S["Selected environment resource snapshot"]
    U --> S
    R --> S
    S --> V["Resource Resolution and Validation"]
    V --> PRE["Rendered Asset Preview"]
    V --> GEN["Package Generation"]
```

每個環境擁有獨立設定，允許在相同 Project 下選擇不同 Template Version、Values、Base Image 與 Project Files。Values 可依環境與 Helm／Dockerfile／Shell 類型匯出、預覽匯入並保存，避免跨環境或跨類型意外覆蓋。

## Deployment Package Generation｜部署資產與打包

```mermaid
flowchart TD
    A["Deployment request"] --> AUTH["Project and environment authorization"]
    AUTH --> RES["Resolve selected resource versions"]
    RES --> VALID["Validate templates, files and configuration"]
    VALID --> GEN["Render Helm / Dockerfile / Shell assets"]
    GEN --> AGG["Assemble project or multi-module package"]
    AGG --> STORE["Store package"]
    STORE --> HIST["Deployment history and download"]
```

預覽與正式打包使用相同的資源解析、驗證與渲染流程。背景工作產生可下載的套件，保存執行環境、狀態、時間與失敗資訊，並支援多模組套件聚合。

後端管理部署資產與套件生成，不直接呼叫 Kubernetes 部署指令；實際部署交由平台外部交付流程執行。

## Storage, Scheduling & Validation｜儲存、排程與驗證

- MySQL 管理 Artifact、Template、Project、環境設定、使用關係、任務與歷史紀錄。
- 檔案儲存負責 Template、Project Files、預覽產物與部署套件；業務資料只需維護必要引用及 metadata。
- 持久化快取支援重啟時載入既有 Build Date 資料，降低重複遠端查詢。
- 排程執行版本更新／完整性查核、可重試任務處理及歷史紀錄整理；啟用與保留週期依部署環境設定。
- 透過權限、資料格式、啟停狀態、相依資源、外部狀態與使用關係等驗證阻擋不安全操作。
- 將資料庫交易與 Registry／檔案等外部操作分開，使用任務狀態、結果校驗與執行紀錄追蹤跨系統流程。
