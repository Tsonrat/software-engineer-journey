# K8s Deploy Tool｜Kubernetes CI/CD Platform

A full-stack Kubernetes CI/CD management platform for container image lifecycle management, registry synchronization, multi-environment configuration and deployment package generation.

一套以 **React、TypeScript、Java 與 Spring Boot** 開發的 Kubernetes CI/CD 管理平台。整合 Artifact、Registry、Template、Project Configuration、Member Management 與 Deployment Package Generation，將映像檔管理、環境設定、部署資產預覽及打包集中在同一個管理介面。

> **Repository Notice｜公開文件說明**
>
> 本 Repository 用於呈現系統架構、功能與工程實務。公開文件不包含原始業務程式碼、Credential、內部服務位址、Registry Host、Cluster Address、實際資源識別資訊或儲存路徑。

## Project Overview｜專案簡介

平台主要涵蓋兩條工作流程：

- **Container Image Lifecycle**：從外部 Registry 取得映像及版本資訊，選擇目標 Registry 與平台架構，進行推送、Digest 驗證、版本更新檢查、使用關係比對與清理管理。
- **Deployment Preparation**：管理 Project、Template、Base Image、Project Files 與各環境 Values，進行部署資產預覽與驗證，產生可下載、可追蹤的 Deployment Package。

```mermaid
flowchart TD
    EXT["External OCI Registries"] --> IMG["Image Whitelist and Version Management"]
    IMG --> TASK["Push Tasks and Integrity Verification"]
    TASK --> H["Harbor"]
    TASK --> G["Google Artifact Registry"]
    H --> USAGE["Image Usage and Version Checks"]
    G --> USAGE
    K["Kubernetes Workloads"] --> USAGE
    IMG --> P["Project Configuration"]
    T["Helm / Dockerfile / Shell Templates"] --> P
    P --> ENV["DEV / UAT / PROD"]
    ENV --> PRE["Preview and Validation"]
    PRE --> PKG["Deployment Package"]
    PKG --> DEL["External CI/CD and Deployment"]
```

> 本平台中的 **Deploy** 指產生 Deployment Package。平台不直接執行 Kubernetes 部署指令；實際部署由平台外部的 Docker、Helm 或 Kubernetes 工作流程執行。

## Core Features｜核心功能

| Area | Description |
| --- | --- |
| **Authentication & Access Control｜登入與權限** | 整合既有 SSO、Session、角色映射、會員及 Project 資源存取控制。 |
| **Registry & Artifact｜映像白名單與 Registry** | 管理 OCI Image、Repository、Tag、Digest、平台架構與來源／目標關聯；支援 Harbor 及 Google Artifact Registry。 |
| **Artifact Push Tasks｜映像同步任務** | 單筆與批次推送、Layer 傳輸進度、任務中斷、繼續、重試及執行紀錄；避免相同目標任務重複執行。 |
| **Image Integrity & Lifecycle｜映像完整性與生命週期** | SHA-256 來源校驗、目標 Digest 驗證、外部版本更新、遠端遺失／未關聯／孤兒版本查核，以及 Kubernetes 映像使用關係與清理保護。 |
| **Template Management｜模板管理** | 管理 Helm、Dockerfile、Shell 的公共模板、Project 自訂模板與版本。 |
| **Project Configuration｜專案設定** | Project Group、Project Hierarchy、多模組結構、DEV／UAT／PROD 設定、Base Image、Project Files 及按環境與類型匯出／匯入 Values。 |
| **Deployment Packages｜部署套件** | 預覽及驗證部署資產、非同步打包、歷史紀錄與結果下載。 |

## Technology Stack｜技術棧

| Area | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, React Router, Axios |
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA |
| Data and Storage | MySQL, File-based Storage, Persistent Cache |
| Identity and Access | SSO, Token / Session Authentication, RBAC, Project-based Access Control |
| Registry and Container | OCI / Docker Registry API, Harbor, Google Artifact Registry |
| Deployment | Docker, Helm, Kubernetes |
| Integrity and Task Management | SHA-256, OCI Manifest / Digest, Async Tasks, Scheduling |
| Code Quality | Static Analysis (SonarQube) |

## Documentation｜詳細文件

| Document | Content |
| --- | --- |
| [Frontend Development｜前端開發](./Frontend.md) | React 管理介面、SSO 與路由、領域 API、映像管理、推送任務、多環境配置及部署套件操作。 |
| [Backend Development｜後端開發](./Backend.md) | Spring Boot 架構、授權、OCI Registry 整合、映像生命週期、排程與快取、環境設定及部署套件產生。 |

<details>
<summary>Related Experience｜其他相關經驗（非本平台核心維護範圍）</summary>

[Observability Verification｜可觀測性測試與驗證](./Observability.md)：曾參與既有監控環境的 Grafana Dashboard、Metrics、Logs 與 Distributed Traces 功能測試，現不負責該監控系統的持續維護。

</details>
