# Observability Verification｜可觀測性測試與驗證

[Project Overview｜專案總覽](./README.md)

本文件記錄先前在團隊既有應用監控環境中的功能測試與驗證經驗。**監控平台並非 K8s Deploy Tool 的核心功能，也不是我目前持續維護的系統。** 監控基礎元件及主要配置由團隊提供，本文件不將其安裝、建置或維護列為個人開發成果。

## Technology Stack｜接觸技術

| Technology | Usage |
| --- | --- |
| Grafana | Dashboard 與 Telemetry 查詢 |
| Prometheus | Kubernetes、Node 和 Application Metrics |
| Loki | Application Logs 與 Kubernetes Logs |
| Tempo | Distributed Traces |
| OpenTelemetry / Odigos | 既有 Telemetry 收集流程 |

## Verification Scope｜測試範圍

- 驗證 Grafana Dashboard 的 Kubernetes／Node 指標與篩選。
- 確認 Metrics、Logs、Traces 在各自後端及 Grafana 的查詢結果。
- 以測試請求比對時間範圍、錯誤上下文與 Trace 路徑。
- 協助確認 Kubernetes 與非 Kubernetes 應用程式的監控資料可見性。

```mermaid
flowchart LR
    A["Existing applications"] --> T["Telemetry collection"]
    T --> M["Prometheus"]
    T --> L["Loki"]
    T --> R["Tempo"]
    M --> G["Grafana"]
    L --> G
    R --> G
    G --> V["Dashboard and query verification"]
```

公開文件僅保留抽象化的驗證經驗，不包含實際監控端點、Dashboard、識別資訊或環境配置。
