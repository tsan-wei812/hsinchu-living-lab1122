# 新竹通 — 後端與資料架構規格書 (Backend & Data Architecture)

## 1. 目標概述
支援高頻度數據寫入（企業/居民）、即時計算 CO2e、複雜查詢與匯出（CBAM/SBTi）。要求可擴展、備援、與資料合規性（審計軌跡）。

## 2. 推薦技術棧（示例）
- API 層：Node.js (TypeScript) 或 Python (FastAPI)
- 認證授權：OAuth2 / OpenID Connect，支援 SSO（政府）
- DB：PostgreSQL（主） + TimescaleDB extension for time-series + Redis (快取 / 暫存)
- 文件儲存：S3-compatible object storage（照片、報表）
- 消息/任務：RabbitMQ 或 Kafka（批次計算、通知）
- ETL/分析：Airflow / Prefect + Data Warehouse (BigQuery / Snowflake) for aggregated exports
- 部署：Kubernetes (GKE/EKS/AKS)，CI/CD pipeline

## 3. 系統概覽（服務）
- auth-service：身分與角色管理
- api-gateway：路由、速率限制、JWT 驗證
- emission-service：企業碳資料模型、計算、驗證
- community-service：任務、驗證、點數系統
- gov-analytics：匯總查詢、報表匯出
- jobs-worker：背景作業（匯出、批次計算、通知）
- file-service：上傳與驗證媒體檔

## 4. 資料模型（重點欄位示例）
1. users
   - id (uuid), email, role (industry/community/gov), org_id?, created_at, last_login
2. organizations
   - id (uuid), name, industry_type, boundary_definition, sbti_target (nullable), created_at
3. industry_emissions
   - id, org_id, year, period_start, period_end, scope1_kg_co2e, scope2_kg_co2e, scope3_kg_co2e, calculated_co2e_kg, data_quality_score, source_reference (JSON), submitted_by, created_at
4. community_actions
   - id, user_id, action_type, date, proof_url, calculated_reduction_kg_co2e, verification_status (pending/verified/rejected), verified_by, created_at
5. reward_points
   - id, user_id, current_points, ledger (JSON[]), created_at
6. export_jobs
   - id, requester_id, export_type, params (JSON), status, file_url, created_at, completed_at

## 5. 範例 SQL 建表（Postgres）
- 只示範 schema 範例（可根據實作加上 constraints/indexes）
- industry_emissions (簡化)
  - id UUID PK
  - org_id UUID FK
  - year INT
  - scope1_kg_co2e NUMERIC
  - scope2_kg_co2e NUMERIC
  - scope3_kg_co2e NUMERIC
  - calculated_co2e_kg NUMERIC
  - data_quality_score SMALLINT
  - created_at TIMESTAMP WITH TIME ZONE DEFAULT now()

## 6. 索引與查詢優化
- 為常用查詢建立複合索引： (org_id, year), (created_at)
- 時序資料採用 TimescaleDB 分區或 table partitioning（按年或月）
- 常用聚合結果使用 materialized views，定期由 background worker 更新

## 7. 安全、合規與資料治理
- 權限分層：RBAC（角色 + 組織隔離）
- 審計：記錄所有數據上傳/修改的 user_id、timestamp、原始 payload（不可變 log）
- 數據保護：靜態加密（PG encrypted columns 或 KMS）、S3 server-side encryption
- 個資：依本地法規處理 PII（最小化存儲、刪除流程）

## 8. 匯出相容性（CBAM / SBTi）
- 定義 export schema map：platform fields -> CBAM/SBTi required fields（例如：scope 分解、基準年、邊界定義、可追溯來源）
- export_jobs 支援 JSON、CSV、ZIP（含 metadata & provenance）
- 每次匯出產生 manifest.json（包含欄位對應、生成時間、來源資料版本）

## 9. 可觀測性 & 監控
- 指標：API latency, error rate, job queue length, export duration
- 日誌：結構化日誌（JSON），關鍵事件追蹤（上傳、驗證、匯出）
- APM：OpenTelemetry + Grafana/Prometheus

## 10. 備援與成本估算（簡要）
- 建議多區部署、資料庫定期備份
- 初期雲端預算估算：NT$150,000/月（視用量）— 後續以實際監控調整
