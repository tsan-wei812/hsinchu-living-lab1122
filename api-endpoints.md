# 新竹通 — 核心 API 列表與介面契約 (Core API Endpoints & Contracts)

通用事項
- 認證：Bearer JWT（OAuth2）
- 內容類型：application/json（上傳檔案使用 multipart/form-data）
- 分頁：標準 query params ?page=&per_page=
- 時區：所有 timestamp 使用 ISO 8601 UTC

---

## A. 認證與使用者
1. POST /api/auth/login
   - 描述：登入（返回 access_token）
   - Request:
     - { "email": "...", "password": "..." }
   - Response 200:
     - { "access_token": "JWT...", "expires_in": 3600, "user": { id, role } }

2. GET /api/auth/me
   - 描述：取得當前使用者資訊
   - Auth: Bearer
   - Response:
     - { id, email, role, org_id, created_at }

---

## B. 企業數據上傳 (Data Submission)
1. POST /api/industry/carbon-data
   - 描述：上傳企業碳排資料（支援批次）
   - Auth: Bearer (role: industry or gov)
   - Request JSON:
     - {
         "org_id": "uuid",
         "year": 2024,
         "period_start": "2024-01-01",
         "period_end": "2024-12-31",
         "scope1_kg": 12345.6,
         "scope2_kg": 23456.7,
         "scope3_kg": 34567.8,
         "source_reference": { "files": ["s3://..."], "notes": "電費帳單" }
       }
   - Validation:
     - year 必填；scope 值 >= 0；org_id 必須為使用者可寫入的組織
   - Response 201:
     - { "id": "uuid", "status": "submitted", "data_quality_score": 80 }
   - Errors:
     - 400: 驗證錯誤（欄位說明）
     - 403: 權限不足

2. PATCH /api/industry/carbon-data/{id}
   - 描述：更新暫存或被拒絕的申報
   - Auth: Bearer
   - Request: 同上（部分欄位可 patch）
   - Response 200: 更新後物件

---

## C. 居民行為紀錄 (Community Submission)
1. POST /api/community/action
   - 描述：上傳居民節碳行為（單筆）
   - Auth: Bearer (role: community)
   - Request:
     - {
         "user_id": "uuid",
         "action_type": "commute_by_bike",
         "date": "2025-05-10",
         "proof": { "type": "photo", "url": "s3://..." },
         "estimated_reduction_kg": 0.5
       }
   - Response 201:
     - { "id": "uuid", "verification_status": "pending" }

2. GET /api/community/actions
   - 描述：查詢使用者行為紀錄（支援篩選）
   - Query: ?user_id=&status=&from=&to=&page=
   - Response 200:
     - { "items": [...], "page":1, "per_page":20, "total": 123 }

---

## D. 查詢 API (Data Retrieval)
1. GET /api/gov/dashboard/total-emission
   - 描述：取得城市總體排放（可篩選）
   - Auth: Bearer (gov or analytics role)
   - Query:
     - ?year=2024&industry_type=manufacturing&region=East
   - Response 200:
     - {
         "year": 2024,
         "total_kg_co2e": 123456789,
         "by_scope": { "scope1": 12345678, "scope2": 23456789, "scope3": 87654321 },
         "by_industry": [ { "industry":"X", "kg": 12345 }, ... ]
       }

2. GET /api/industry/{id}/trial-fee
   - 描述：碳費試算 (情境分析)
   - Auth: Bearer
   - Query: ?year=2025&carbon_price_twd_per_ton=2000&cbam_scenario=high
   - Response 200:
     - {
         "org_id": "uuid",
         "base_emissions_ton": 123.45,
         "carbon_price": 2000,
         "estimated_fee_twd": 246900,
         "cbam_estimated_cost": 120000
       }

---

## E. 匯出 / 國際輸出 (International Export)
1. POST /api/gov/export/hsinchu-model
   - 描述：建立城市永續報告數據包（CBAM/SBTi 相容）
   - Auth: Bearer (role: gov)
   - Request JSON:
     - {
         "year": 2024,
         "include_industries": ["manufacturing","services"],
         "format": "zip", // options: json, csv, zip
         "fields": ["org_id","year","scope1","scope2","scope3","boundary_definition"]
       }
   - Response 202:
     - { "job_id": "uuid", "status": "queued" }
   - 完成後可透過 GET /api/exports/{job_id} 取得 file_url

2. GET /api/exports/{job_id}
   - 描述：查詢匯出工作狀態與下載連結
   - Response:
     - { "job_id","status","file_url","manifest": { "format": "CBAM-compatible-v1", "generated_at": "..." } }

匯出資料範例 (manifest.json 重要欄位)
- report_year
- baseline_year (2005)
- aggregated_emissions_by_scope
- organization_list [ { org_id, name, boundary_definition, sbti_target } ]
- provenance (dataset_version, generated_by, checksums)

---

## F. 其他系統性需求
- Rate limiting：1000 requests / minute / org（可調）
- Webhooks：支援匯出完成、驗證結果等事件通知
- 錯誤格式：
  - 400 { "error": "validation_error", "details": { "field": "message" } }
  - 401 { "error": "unauthorized" }
  - 403 { "error": "forbidden" }
  - 429 { "error": "rate_limited", "retry_after": 30 }

---

## G. 備註：CBAM / SBTi 欄位映射建議
- CBAM 需要：product/commodity 層級的排放強度、邊界與來源證明 -> 平台匯出時若無 product-level 資料，需註明缺口並提供可追溯的原始帳單/憑證清單
- SBTi 需要：組織邊界、基準年、目標值與進度 -> org 表應含 sbti_target 與 target_base_year，以及定期的 target_progress 記錄

```