# 作業資訊調查表（OpsJobServey）Claude Code 指令包

> 依據附件 `作業資訊調查表.xlsx`（3 個工作表：作業資訊調查表、欄位說明、腳本關聯關係確認）設計。
> 這份調查表本質是 **Control-M 排程作業盤點表**（欄位說明裡有 Control-M 欄位對照），系統目標是把 Excel 改成可多人維護、可檢查依賴關係、可匯入匯出的網頁系統。
> 使用方式：先把「前置作業」整段貼給 Claude Code，之後依 Stage 0 → 7 逐段貼上，每段完成並驗收後再進下一段。每段都已重複嵌入所需的欄位對照表與規則，不依賴模型記憶。

---

## 0. 使用前須知（請先看）

### 0.1 我對需求的預設假設（有不同請先改再貼）

| 項目 | 預設值 | 原因 |
|---|---|---|
| 專案資料夾名稱 | `OpsJobServey` | 你只給了中文系統名稱，這是自訂的英文名 |
| Java base package | `com.company.opsjobsurvey` | 請改成你們公司實際 package |
| 資料庫名稱 | `OpsJobSurvey`（SQL Server） | 你只說 SQL Server，沒給庫名；連線資訊全部走環境變數 |
| 登入／權限 | **本版不做**，建立者以 HTTP Header `X-User` 取得，沒有就記為 `system` | 需求未提；銀行內部若需要 AD/LDAP 登入，可另開一段 |
| 必填欄位 | 作業基本資訊前 6 欄 + 執行路徑 + 主機 + 執行用戶 | Excel 說明「藍色欄位為必填」，但表頭儲存格顏色實測全部相同，無法判讀；已做成設定檔 `RequiredFieldsConfig`，可自行調整 |
| 額外欄位 | 日曆、需超時告警時長、資源要求 | 這 3 個欄位**只出現在「欄位說明」工作表**，主表沒有；本系統加入為選填欄位，匯出時放在主表最右側 |
| 腳本關聯關係確認 | 視為「每個系統一筆確認紀錄」：系統名稱、責任人、確認時間、備註 | 該工作表只有表頭沒有資料 |

### 0.2 範例資料中發現的細節（已納入設計）

1. 作業編號是 `0001`、`0002` 這種**帶前導 0 的字串**，且 `0001` 在「計費系統」與「NXC DataCoordinator配信系統」都出現 → 唯一鍵是 `(應用名稱代碼, 作業編號)`，不是單看作業編號。
2. 「作業群組名稱」用反斜線表示父子層級，例如 `JF_NEC_0 \ TXT_COM_DWHDAY` → 以字串保存，介面提供階層篩選。
3. 「前置作業／後置作業」填的有三種：同系統作業名（`0002SH-dbupdateIf`）、外部作業（`台幣主機批次`）、群組參照（`作業群組名稱 = JF_NEC_1 \ NEC_ACNT_PB_PB`）→ 系統分成 JOB / EXTERNAL / FOLDER 三類解析。
4. 「開始時間」說明寫「時間或時間段」，所以不是單純 HH:MM，需接受 `01:15` 或 `01:00-02:00`。
5. 範例第 5 列：迴圈間隔寫成「每2分鐘跑一次」、平均執行時長寫成「20分鐘」→ 這兩欄保留文字，另外解析出分鐘數只用於時間軸。
6. 「執行用戶」格式是 `batch(OS用戶)`、`dbrun(DB用戶)` → 另外解析出 OS／DB 類型供篩選。
7. 「執行路徑」可含多行與參數（第 9 列有 `{{ODS_PGM}}`、`{SYS}` 等）→ 用 `NVARCHAR(MAX)` 並保留換行。
8. 「欄位說明」的「雙位字元」欄標示 `N` 的欄位（Application、Folder、Job Name、Job Type、Host、From/To Time、Cyclic）代表 Control-M 不接受中文，但範例資料的作業類型本身就是中文（`執行腳本`），所以這項只做**警告**，不阻擋（Stage 7，選配）。

### 0.3 環境前提

- 前端：Angular（最新穩定版）standalone + Angular Material；後端：Spring Boot 3.x、Java 21、Maven；資料庫：SQL Server。
- 測試機**可能無法連外網**：前端不得使用 CDN（Google Fonts、Material Icons CDN 一律禁止），圖示與字型必須以 npm 套件本機打包。
- 回答與程式註解一律使用繁體中文。

### 0.4 前置作業（人工）

1. 建立資料夾 `OpsJobServey/`，裡面放 `backend/`、`frontend/`。
2. 在 SQL Server 先建空資料庫：`CREATE DATABASE OpsJobSurvey COLLATE Chinese_Taiwan_Stroke_CI_AS;`
3. 在專案根目錄開啟 Claude Code。

---

## Stage 0：專案規則與骨架

````text
你現在要協助開發一個前後端分離系統，名稱「作業資訊調查表」，專案資料夾 OpsJobServey。請用繁體中文回答與寫註解。

【系統用途】
把 Control-M 排程作業盤點用的 Excel「作業資訊調查表」改成網頁系統：多人維護作業資料、檢查前置/後置作業依賴關係、檢視調度時間軸、可用原本 Excel 格式匯入與匯出。

【技術】
- 前端：Angular（最新穩定版）+ standalone components + Angular Material，目錄 frontend/
- 後端：Spring Boot 3.x、Java 21、Maven，目錄 backend/
- 資料庫：SQL Server（資料庫名稱預設 OpsJobSurvey，連線資訊全部用環境變數 DB_URL、DB_USER、DB_PASSWORD）
- base package：com.company.opsjobsurvey
- 資料庫結構變更一律用 Flyway（src/main/resources/db/migration），spring.jpa.hibernate.ddl-auto 一律設 none
- 測試機可能無法連外網：前端禁止使用任何 CDN（字型、圖示都必須從 npm 套件本機打包）

【這個階段只做以下事情，不要做其他功能】
1. 建立 OpsJobServey/CLAUDE.md，內容包含下列「專案規則」整段（原文放入，之後每次都要遵守）。
2. 建立 backend 骨架：Spring Initializr 等效的 pom.xml（依賴：spring-boot-starter-web、data-jpa、validation、actuator、mssql-jdbc、flyway-core、flyway-sqlserver、apache poi poi-ooxml、lombok、springdoc-openapi-starter-webmvc-ui、spring-boot-starter-test），啟動類別、application.yml（含 dev profile）、全域例外處理 GlobalExceptionHandler。
3. 建立 frontend 骨架：用 Angular CLI 建立專案（standalone、routing、SCSS），安裝 Angular Material 與本機圖示套件（@fontsource/roboto、material-icons），在 angular.json / styles 引用本機套件；建立 proxy.conf.json 把 /api 轉到 http://localhost:8080；package.json 的 start 指令為 ng serve --host 0.0.0.0 --proxy-config proxy.conf.json。
4. 建立 README.md：說明如何啟動前後端、環境變數、資料庫建立語法。
5. 完成後執行 mvn -q clean package -DskipTests 與 ng build，兩者必須成功。後端此時還沒有資料表，Flyway 先放一個空的 V1__init.sql（只有註解），啟動時若連不到資料庫要有清楚的錯誤訊息。

【專案規則（請完整寫進 CLAUDE.md）】
1. 語言：回覆、程式註解、commit 訊息、README 一律繁體中文；程式識別字用英文。
2. 後端分層：controller → service → repository；controller 只負責參數驗證與轉換，不寫商業邏輯；Entity 不可直接回傳給前端，必須轉 DTO。
3. 例外格式：統一使用 Spring 的 ProblemDetail，欄位驗證失敗時多帶 errors 陣列，每筆為 {field, message}。
4. Entity 內所有集合欄位必須是可變集合（new ArrayList<>() / new HashSet<>()），禁止用 List.of()、Set.of()、Collections.emptyList() 當預設值，否則 Hibernate merge 會丟 UnsupportedOperationException。
5. 列舉欄位一律 @Enumerated(EnumType.STRING)。
6. 時間：資料庫用 DATETIME2，Java 用 LocalDateTime，時區視為 Asia/Taipei；「開始時間」「最晚完成時間」是時刻字串 HH:mm，不是日期時間。
7. 資料庫欄位命名 snake_case，Java 屬性 camelCase，設定 SpringPhysicalNamingStrategy 以外的命名策略時要先告知我。
8. 軟刪除：所有主要資料表用 is_deleted 旗標，查詢預設排除已刪除資料。
9. 樂觀鎖：主要 Entity 加 @Version；更新衝突回 409。
10. 前端：Angular Material 的 mat-datepicker-toggle 要用 [for]="picker"（不是 forDatepicker）；表單一律 Reactive Forms；不使用 any，型別明確；禁止 CDN。
11. 修改既有檔案前先重新讀取該檔案，不要憑記憶修改；不要用整檔覆寫當作 fallback，除非先備份並確認是 UTF-8 無 BOM。
12. 每完成一個功能就補單元測試，mvn test 與 ng build 必須通過才算完成。
13. 不要擅自新增需求以外的功能；有疑問先列在回報裡，不要自行假設後繼續做。

完成後回報：建立了哪些檔案、兩個 build 指令的結果、有哪些疑問。
````

**Stage 0 驗收：** `mvn clean package` 與 `ng build` 成功；`CLAUDE.md` 有 13 條規則；前端沒有任何 `https://fonts.googleapis.com` 之類的外部連結。

---

## Stage 1：資料庫結構、Entity、字典資料

````text
請繼續 OpsJobServey 專案（先閱讀 CLAUDE.md 並遵守）。這個階段只做「資料庫結構 + Entity + Repository + 字典資料」，不要寫 Controller 與業務邏輯。

【背景】
系統要取代 Excel「作業資訊調查表」。主表每一列是一個排程作業。以下是 Excel 欄位與資料庫的對照（共 26 欄；前 23 欄來自主表，最後 3 欄只出現在 Excel 的「欄位說明」工作表，本系統加入為選填欄位）：

| # | Excel 欄位（Control-M 對應） | DB 欄位 | Java 屬性 | 型別 | 必填 | 範例 |
|---|---|---|---|---|---|---|
| 1 | 應用系統 | app_name | appName | NVARCHAR(100) | 是 | 計費系統 |
| 2 | 應用名稱代碼（欄位說明稱「應用系統代碼」；Control-M: Application） | app_code | appCode | NVARCHAR(30) | 是 | SH、NEC-DC、DWH-ETL |
| 3 | 作業群組名稱（Folder） | folder_name | folderName | NVARCHAR(200) | 是 | JFP_D；JF_NEC_0 \ TXT_COM_DWHDAY（反斜線表示父子層級） |
| 4 | 作業編號 | job_no | jobNo | NVARCHAR(20) | 是 | 0001（字串，保留前導 0） |
| 5 | 作業名（Job Name） | job_name | jobName | NVARCHAR(200) | 是 | 0001SH-FTbackup |
| 6 | 作業類型（Job Type） | job_type | jobType | NVARCHAR(50) | 是 | 執行腳本、資料庫存儲過程、等檔 |
| 7 | 作業功能（Description） | description | description | NVARCHAR(500) | 否 | 可多行 |
| 8 | 資料來源 | data_source | dataSource | NVARCHAR(200) | 否 | 本機、FTP伺服器 |
| 9 | 資料目標 | data_target | dataTarget | NVARCHAR(200) | 否 | 核心系統 |
| 10 | 前置作業 | pre_jobs | preJobs | NVARCHAR(500) | 否 | 0002SH-dbupdateIf；台幣主機批次 |
| 11 | 後置作業（欄位說明稱「後續作業」） | post_jobs | postJobs | NVARCHAR(500) | 否 | 0002SH-mdm_cpm |
| 12 | 執行路徑（What）命令或檔案全路徑 | exec_path | execPath | NVARCHAR(MAX) | 是 | /app/jifei/yunxing.sh；可多行含參數 |
| 13 | 執行作業的主機（Host/Host Group） | exec_host | execHost | NVARCHAR(200) | 是 | 192.168.X.1 |
| 14 | 執行用戶（Run as），需註明 OS 用戶或 DB 用戶 | run_as | runAs | NVARCHAR(100) | 是 | batch(OS用戶)、dbrun(DB用戶) |
| 14a | （由 run_as 解析） | run_as_type | runAsType | VARCHAR(10) | 否 | OS / DB |
| 15 | 開始時間（From Time），HH:MM 或時間段 | start_time | startTime | NVARCHAR(50) | 否 | 01:15；01:00-02:00 |
| 16 | 最晚完成時間（To Time），HH:MM | latest_end_time | latestEndTime | CHAR(5) | 否 | 02:30 |
| 17 | 迴圈執行（Cyclic），Y/N | is_cyclic | cyclic | BIT | 是（預設 0） | Y → 1 |
| 18 | 迴圈間隔 | cycle_interval | cycleInterval | NVARCHAR(100) | 否 | 每2分鐘跑一次 |
| 19 | 迴圈次數 | cycle_count | cycleCount | INT | 否 | 5 |
| 20 | 平均執行時長 | avg_duration | avgDuration | NVARCHAR(50) | 否 | 20分鐘 |
| 21 | 處理措施 | error_action | errorAction | NVARCHAR(500) | 否 | 重新執行 |
| 22 | 連絡人 | contact | contact | NVARCHAR(200) | 否 | 王工 |
| 23 | 備註 | remark | remark | NVARCHAR(500) | 否 | 營業日執行 |
| 24 | 日曆（僅欄位說明有） | calendar_name | calendarName | NVARCHAR(100) | 否 | Workingdate_calendar、Weekly_calendar |
| 25 | 需超時告警時長（僅欄位說明有） | alert_timeout | alertTimeout | NVARCHAR(50) | 否 | 40分鐘 |
| 26 | 資源要求（僅欄位說明有） | resource_req | resourceReq | NVARCHAR(500) | 否 | 排它資源 TAPE |

必填欄位清單不要寫死在 Entity：建立 RequiredFieldsConfig（@ConfigurationProperties，前綴 app.required-fields），預設為 appName、appCode、folderName、jobNo、jobName、jobType、execPath、execHost、runAs。

【請建立 Flyway 腳本 V1__init_schema.sql，包含下列資料表】

1) dbo.job_survey：上表 26 欄（含 14a）+ 共用欄位 is_deleted BIT NOT NULL DEFAULT 0、version BIGINT NOT NULL DEFAULT 0、created_at DATETIME2(0) NOT NULL DEFAULT SYSDATETIME()、created_by NVARCHAR(50) NOT NULL DEFAULT N'system'、updated_at DATETIME2(0) NULL、updated_by NVARCHAR(50) NULL；主鍵 id BIGINT IDENTITY(1,1)。
   索引：
   - 唯一過濾索引 ux_job_survey_app_jobno ON (app_code, job_no) WHERE is_deleted = 0
   - 唯一過濾索引 ux_job_survey_app_folder_name ON (app_code, folder_name, job_name) WHERE is_deleted = 0
   - 一般索引：exec_host、app_code、job_type

2) dbo.job_dependency：由 pre_jobs / post_jobs 解析出的關係（衍生資料，每次儲存作業時重建）
   id BIGINT IDENTITY PK；job_id BIGINT NOT NULL（FK → job_survey，ON DELETE CASCADE）；direction VARCHAR(4) NOT NULL CHECK IN ('PRE','POST')；dep_type VARCHAR(10) NOT NULL CHECK IN ('JOB','FOLDER','EXTERNAL')；related_job_id BIGINT NULL（FK → job_survey，不要 cascade）；related_text NVARCHAR(300) NOT NULL。

3) dbo.script_relation_confirm（Excel 第三個工作表「腳本關聯關係確認」）
   id BIGINT IDENTITY PK；system_name NVARCHAR(100) NOT NULL（系統名稱）；owner_name NVARCHAR(100) NOT NULL（責任人）；confirmed_at DATETIME2(0) NULL（確認時間）；remark NVARCHAR(500) NULL（備註）；加上與 job_survey 相同的共用欄位。

4) dbo.job_type_dict：code NVARCHAR(50) PK、sort_no INT NOT NULL、enabled BIT NOT NULL DEFAULT 1。

5) dbo.import_batch：id BIGINT IDENTITY PK、file_name NVARCHAR(260)、mode VARCHAR(10)、total_rows INT、inserted_rows INT、updated_rows INT、skipped_rows INT、error_rows INT、report_json NVARCHAR(MAX)、created_at DATETIME2(0) DEFAULT SYSDATETIME()、created_by NVARCHAR(50)。

【V2__seed_job_type.sql：作業類型字典，依序】
命令、指令檔、資料庫作業（Excel 說明列的三種標準類型），再加上範例資料出現過的：執行腳本、資料庫存儲過程、資料庫SSIS package、等檔、Run ODS DDL。注意：作業類型在介面上要允許「輸入字典以外的值」，字典只做建議清單。

【V3__seed_demo_data.sql：範例資料（只在 dev profile 執行）】
用 Flyway 的 spring.flyway.locations 或 profile 設定，讓 V3 只在 dev profile 套用。把 Excel 範例的 5 筆作業寫入（job_name、前後置、時間都照原表）：
  1. 計費系統 / SH / JFP_D / 0001 / 0001SH-FTbackup / 執行腳本 / 向FTP伺服器傳輸檔 / 本機→FTP伺服器 / 前置 0002SH-dbupdateIf / 後置 0003SH-mdm_cpm / /app/jifei/yunxing.sh / 192.168.X.1 / batch(OS用戶) / 01:15 / 02:30 / 迴圈 Y / 每2分鐘跑一次 / 5 / 20分鐘 / 打電話聯繫1234567890解決 / 王工
  2. 計費系統 / SH / JFP_D / 0002 / 0002SH-dbupdateIf / 資料庫存儲過程 / 每週全域更新一遍客戶資訊 / 客戶資訊伺服器→本機 / 後置 0001SH-FTbackup / exec sp_get_mdm_org / 192.168.X.1 / dbrun(DB用戶) / 03:00 / 03:30 / N / 30分鐘 / 重新執行 / 王工
  3. 計費系統 / SH / JFP_D / 0003 / 0003SH-mdm_cpm / 資料庫SSIS package / 出庫單介面（換行）銷售訂單介面 / 本機→核心系統 / 前置 0001SH-FTbackup / g:\data_transfer\mdm_yuesai\mdm_cpm.dtsx / 192.168.1.1 / dbrun(DB用戶) / 20:00 / 20:10 / N / 5分鐘 / 運行XX目錄下的XX.bat腳本 / 王工
  4. NXC DataCoordinator配信系統 / NEC-DC / JF_NEC_0 \ TXT_COM_DWHDAY / 0001 / Watch_DWHDAY / 等檔 / 等檔到位 / 本機→本機 / 前置 台幣主機批次 / F:\TCCBDW\source\TXT\COM\DWHDAY.TXT / 172.16.X.XX / admin(OS用戶) / 21:30 / 22:30 / N / Retry次數: 1次 / DWH組成員 / 備註 營業日執行
  5. 資料倉儲ETLM / DWH-ETL / D_NEC_PB \ PB_REC / 0002 / CRT_ODS_TABLE / Run ODS DDL / 目標 DWH資料庫 / 前置 作業群組名稱 = JF_NEC_1 \ NEC_ACNT_PB_PB / 執行路徑兩行：「{{ODS_PGM}}\{SYS}\{TABLE}\ODS_D_{TABLE}.ddl」換行「**使用系統參數: {{ODS_PGM}}=E:\TCCBDW\pgm\ods」換行「**使用JOB參數: {SYS}=PB,{TABLE}=PB_REC」 / 172.16.X.XX / etladm(DB用戶) / 迴圈 N / DWH組成員 / 備註 需要CREATE TABLE時才執行
  （注意：第 5 筆沒有開始時間、最晚完成時間；run_as_type 由 run_as 括號內容解析為 OS 或 DB。）

【Entity 與 Repository】
- JobSurvey（對應 job_survey）、JobDependency、ScriptRelationConfirm、JobTypeDict、ImportBatch；JobSurvey 與 ScriptRelationConfirm 共用 @MappedSuperclass AuditableEntity（id、isDeleted、version(@Version)、createdAt/By、updatedAt/By，使用 JPA AuditingEntityListener；createdBy/updatedBy 取自 HTTP Header X-User，沒有則 "system"，請實作 AuditorAware）。
- Repository：JobSurveyRepository 要有 existsByAppCodeAndJobNoAndIsDeletedFalse、findByAppCodeAndJobNoAndIsDeletedFalse，並繼承 JpaSpecificationExecutor（下一階段做動態查詢）。
- 寫一個 JobSurveyRepositoryTest：因為唯一過濾索引是 SQL Server 專有語法，H2 無法代替，請用 @SpringBootTest 連實際 SQL Server，並加上 @EnabledIfEnvironmentVariable(named="DB_URL", matches=".+")，沒有設定資料庫環境變數時自動略過。驗證：新增後軟刪除再用相同 (app_code, job_no) 新增可以成功；未刪除時重複新增會違反唯一索引。

完成條件：mvn clean package 成功（無資料庫環境變數時測試自動略過）；有設定 DB 環境變數時 Flyway 能建好 5 張表並載入 dev 範例資料 5 筆；回報建立的檔案清單與任何疑問。
````

**Stage 1 驗收：** Flyway 跑完有 5 張表；dev 啟動後 `job_survey` 有 5 筆；`0001` 同時存在 SH 與 NEC-DC 不會衝突。

---

## Stage 2：作業 CRUD、查詢、驗證、腳本關聯確認 API

````text
請繼續 OpsJobServey 專案（先閱讀 CLAUDE.md 並遵守）。這個階段只做後端「作業資料維護 API」與「腳本關聯關係確認 API」，不做 Excel 匯入匯出、不做依賴分析（那是後面階段）。

【背景：欄位對照（務必照此，不要自行改名）】
JobSurvey 共 26 個可編輯欄位（含 3 個僅欄位說明有的選填欄位）：
- 作業基本資訊：appName(應用系統,必填,≤100)、appCode(應用名稱代碼,必填,≤30)、folderName(作業群組名稱,必填,≤200)、jobNo(作業編號,必填,≤20,字串保留前導 0)、jobName(作業名,必填,≤200)、jobType(作業類型,必填,≤50)、description(作業功能,≤500)、dataSource(資料來源,≤200)、dataTarget(資料目標,≤200)
- 執行條件：preJobs(前置作業,≤500)、postJobs(後置作業,≤500)
- 執行資訊：execPath(執行路徑,必填,可多行,不限長度)、execHost(執行作業的主機,必填,≤200)、runAs(執行用戶,必填,≤100，格式如 batch(OS用戶)、dbrun(DB用戶))，runAsType 由後端解析不接受前端輸入
- 調度時間：startTime(開始時間,HH:mm 或時間段,≤50)、latestEndTime(最晚完成時間,HH:mm)、cyclic(迴圈執行,boolean)、cycleInterval(迴圈間隔,≤100)、cycleCount(迴圈次數,整數)、avgDuration(平均執行時長,≤50，例如 20分鐘)
- 異常處理：errorAction(處理措施,≤500)、contact(連絡人,≤200)
- 備註：remark(≤500)
- 補充欄位（僅欄位說明有）：calendarName(日曆,≤100)、alertTimeout(需超時告警時長,≤50)、resourceReq(資源要求,≤500)
必填欄位以 RequiredFieldsConfig 為準（Stage 1 已建立），不要在 DTO 的 @NotBlank 寫死；請寫一個自訂驗證器依設定動態檢查，錯誤訊息格式為「{欄位中文名}為必填」。

【驗證規則（全部寫成 JobSurveyValidator，並有單元測試）】
1. latestEndTime 必須符合 ^([01]\d|2[0-3]):[0-5]\d$。
2. startTime 允許空白、HH:mm、或 HH:mm-HH:mm / HH:mm~HH:mm 時間段（兩端都要是合法時間）；時間段起訖允許跨午夜。
3. cyclic = true 時 cycleInterval 必填，cycleCount 若有填必須 ≥ 1；cyclic = false 時若有填迴圈間隔或次數，產生「警告」（不阻擋儲存）。
4. runAs 若符合 ^(.+?)[（(]\s*(OS|DB)\s*用戶\s*[)）]$ 則解析 runAsType 為 OS 或 DB，不符合時 runAsType 為 null 並產生「警告」。
5. (appCode, jobNo) 在未刪除資料中不可重複；(appCode, folderName, jobName) 在未刪除資料中不可重複。更新時要排除自己。重複回 409，訊息要指出是哪一組鍵。
6. startTime 與 preJobs 都是空白時，產生「警告」：此作業沒有觸發條件。
7. 警告不阻擋儲存，但回傳在 response 的 warnings 陣列。

【API（路徑前綴 /api/v1）】
- GET /jobs：分頁查詢。參數 page、size(預設 20,最大 200)、sort(預設 appCode,jobNo)、keyword（對 jobName、description、execPath、contact 做 LIKE）、appCode、folderName（支援「前綴階層」查詢：以反斜線分隔，選父層要包含所有子層）、jobType、execHost、runAsType、cyclic、hasStartTime(true/false)。使用 Specification 動態組合；空字串視為未傳。
- GET /jobs/{id}、POST /jobs、PUT /jobs/{id}（帶 version，衝突回 409）、DELETE /jobs/{id}（軟刪除）、POST /jobs/{id}/copy（複製：jobNo 與 jobName 後面自動補 "-copy"，若重複則遞增 -copy2、-copy3；複製後不帶前置/後置作業）。
- 儲存 / 更新時：先驗證 → 解析 runAsType → 存檔 → 重建 job_dependency（此階段先留一個 DependencyService.rebuild(jobId) 空實作介面，下一階段才實作，不要在這裡寫解析邏輯）。
- GET /jobs/filters：回傳篩選用清單 { appCodes: [{appCode, appName}], folders: [...去重後的所有 folderName...], jobTypes: [...], hosts: [...] }。
- GET /dictionaries/job-types：回傳 job_type_dict 啟用中的清單（依 sort_no）。
- GET /meta/field-help：回傳 26 個欄位的說明，格式 [{field:"appCode", label:"應用名稱代碼", group:"作業基本資訊", required:true, help:"應用系統縮寫", controlM:"Application"}]。說明文字用 Excel「欄位說明」工作表原文：
  應用系統=應用名稱；應用系統代碼=應用系統縮寫；作業群組名稱=多個 Job 所組成有父子關係之作業群組；作業編號=為便於JOB識別，給作業一個唯一的編號或序號；作業名=作業的名稱；作業類型=作業的類型，可以是：命令、指令檔、資料庫作業；作業功能=簡單描述作業的功能；資料來源=該作業資料的來源；資料目標=該作業資料的去向；執行路徑=作業調用的命令或檔的全路徑；執行作業的主機=作業在哪台機器上執行；執行用戶=作業執行所使用的系統使用者；開始時間=開始執行作業的時間或時間段，如果該作業依賴於其他作業則忽略該項；最晚完成時間=該作業是否有最晚完成時間的限制，如果有則填寫，格式為hh:mm；迴圈執行=如果該作業會迴圈執行，如是則注明Yes（一天內多次執行為迴圈作業）；迴圈間隔=如果迴圈執行，則注明迴圈間隔；迴圈次數=作業迴圈執行的次數；日曆=該作業調度的具體日期，可將擁有同樣工作日期的作業抽象成工作日曆，例如 Workingdate_calendar、Weekly_calendar；平均執行時長=該作業過去執行的平均時長，請估計一個值，不清楚則忽略；需超時告警時長=該作業執行超出計畫時間需要告警的時間，填寫從開始到需要告警的時長；前置作業=該作業需要等待的作業，如果是外部作業請注明應用系統；後續作業=依賴該作業的作業，如果是外部作業請注明應用系統；資源要求=作業對資源的要求，可以是數量資源（如 A 類 SAP 作業不能超過 100）、排它資源（如 TAPE 只能給一個作業使用）或共用資源（如空閒 CPU 有 80% 才能運行）；處理措施=作業異常情況的處理措施，如通知方式或行動，例如 Email 通知某人、重新運行作業；連絡人=出現異常時聯繫誰。
  Control-M 對照：應用系統代碼=Application、作業群組名稱=Folder、作業名=Job Name、作業類型=Job Type、作業功能=Description、執行路徑=What、執行作業的主機=Host/Host Group、執行用戶=Run as、開始時間=From Time、最晚完成時間=To Time、迴圈執行=Cyclic。
- 腳本關聯關係確認（Excel 第 3 個工作表，欄位：系統名稱、責任人、確認時間、備註）：
  GET /script-confirmations（分頁+keyword）、POST、PUT /{id}、DELETE /{id}（軟刪除）。欄位 systemName(必填≤100)、ownerName(必填≤100)、confirmedAt(ISO 日期時間，可空)、remark(≤500)。
  GET /script-confirmations/coverage：列出目前 job_survey 裡出現過的所有 appName，並標示是否已有對應的確認紀錄（以 systemName 完全相同比對）與最近一次確認時間，供前端顯示「哪些系統尚未確認」。

【測試】
- JobSurveyValidatorTest：上面 7 條規則逐條測正常與異常案例（至少 20 個 case，含跨午夜時間段、全形括號的 runAs）。
- JobSurveyControllerTest（@WebMvcTest + mock service）：驗證欄位驗證錯誤的 ProblemDetail 格式、409 衝突。
- 若有設定資料庫環境變數，另寫一個整合測試跑完整 CRUD + 複製；沒有則略過。

【完成條件】mvn clean package 成功；用 curl 或 .http 檔示範以下呼叫並貼出結果：新增一筆、重複新增得 409、查詢 keyword=FTP、複製、軟刪除後查不到。回報建立的檔案、疑問。
````

**Stage 2 驗收：** 重複 `(SH, 0001)` 回 409；`runAs=batch(OS用戶)` 解析為 OS；`GET /meta/field-help` 回傳 26 筆。

---

## Stage 3：Excel 匯入與匯出（沿用原表格式）

````text
請繼續 OpsJobServey 專案（先閱讀 CLAUDE.md 並遵守）。這個階段只做「Excel 匯入與匯出」，使用 Apache POI。測試用範例檔在 docs/作業資訊調查表.xlsx。

【背景：原始 Excel 結構（必須精確支援）】
活頁簿有 3 個工作表：
1) 「作業資訊調查表」（主表，範例資料 5 筆）
   - 第 1 列：標題「作業資訊調查表」（合併 A1:V1）
   - 第 2 列：群組表頭（合併儲存格）：A2:I2「作業基本資訊」、J2:K2「執行條件」、L2:N2「執行資訊」、O2:T2「調度時間」、U2:V2「異常處理」、W2「備註」
   - 第 3 列：欄位表頭，依序為（含換行文字）：
     A 應用系統 / B 應用名稱代碼 / C 作業群組名稱 / D 作業編號 / E 作業名 / F 作業類型 / G 作業功能 / H 資料來源 / I 資料目標 / J 前置作業 / K 後置作業 / L「執行路徑\n（命令或檔路徑）」/ M 執行作業的主機 / N「執行用戶\n（請注明OS用戶或DB用戶）」/ O「開始時間\n(HH:MM)」/ P「最晚完成時間\n(HH:MM)」/ Q「迴圈執行\n(Y/N)」/ R 迴圈間隔 / S 迴圈次數 / T 平均執行時長 / U 處理措施 / V 連絡人 / W 備註
   - 第 4 列：填寫說明列（例如 D4「為便於JOB識別，給作業一個唯一的編號或序號。」、A4 為文字「應用名稱」、B4「應用名稱代碼」、C4「作業群組名稱」），不是資料，匯入時必須略過
   - 第 5 列起：資料。作業編號是文字（如 0001），開始時間與最晚完成時間在檔案裡是 Excel 時間格式（例如 01:15），部分儲存格有換行（作業功能、執行路徑）
2) 「欄位說明」：第 1 列備註「藍色欄位為必填項，填寫說明如下」，第 2 列表頭「欄位／Control-M欄位／雙位字元／填寫說明」，第 3 列起為各欄位說明（共 25 列，含 日曆、需超時告警時長、資源要求 這三個主表沒有的欄位）
3) 「腳本關聯關係確認」：第 1 列標題「腳本聯絡關係確認」（合併 A1:D1），第 2 列表頭「系統名稱／責任人／確認時間／備註」，第 3 列起為資料（範例是空的）

【欄位對照（匯入匯出共用，DB 欄位已在 Stage 1 建立）】
| Excel 表頭（正規化後） | Java 屬性 | 型別／轉換 |
|---|---|---|
| 應用系統 | appName | 文字 |
| 應用名稱代碼（別名：應用系統代碼） | appCode | 文字 |
| 作業群組名稱 | folderName | 文字 |
| 作業編號 | jobNo | 文字；若儲存格是數值，轉成字串後補前導 0 到 4 位，並產生「警告：作業編號為數值，已補零」 |
| 作業名 | jobName | 文字 |
| 作業類型 | jobType | 文字 |
| 作業功能 | description | 文字，保留換行 |
| 資料來源 | dataSource | 文字 |
| 資料目標 | dataTarget | 文字 |
| 前置作業 | preJobs | 文字 |
| 後置作業（別名：後續作業） | postJobs | 文字 |
| 執行路徑 | execPath | 文字，保留換行 |
| 執行作業的主機 | execHost | 文字 |
| 執行用戶 | runAs | 文字 |
| 開始時間 | startTime | Excel 時間 → "HH:mm"；文字原樣保留（可能是時間段如 01:00-02:00） |
| 最晚完成時間 | latestEndTime | Excel 時間 → "HH:mm"；文字需符合 HH:mm |
| 迴圈執行 | cyclic | Y/Yes/是/TRUE/1 → true；N/No/否/FALSE/0/空白 → false |
| 迴圈間隔 | cycleInterval | 文字 |
| 迴圈次數 | cycleCount | 整數 |
| 平均執行時長 | avgDuration | 文字 |
| 處理措施 | errorAction | 文字 |
| 連絡人 | contact | 文字 |
| 備註 | remark | 文字 |
| 日曆 | calendarName | 文字（選填欄，原表沒有） |
| 需超時告警時長 | alertTimeout | 文字（選填欄，原表沒有） |
| 資源要求 | resourceReq | 文字（選填欄，原表沒有） |

【匯入規則】
1. 依「表頭文字」對應欄位，不依欄位位置。表頭正規化：移除所有空白與換行，並移除全形或半形括號及括號內文字（例如「執行路徑\n（命令或檔路徑）」→「執行路徑」，「開始時間\n(HH:MM)」→「開始時間」）；套用上表別名。找不到必要表頭（依 RequiredFieldsConfig）→ 整份檔案回報錯誤並停止。
2. 表頭列自動偵測：在前 10 列中找「包含最多已知欄位名稱」的那一列（範例是第 3 列）；表頭下一列若內容像說明列（例如 appCode 欄的值等於「應用名稱代碼」，或 jobNo 欄的值以「為便於」開頭）則略過。
3. 完全空白的列略過；只有部分欄位有值但缺少必填欄位 → 該列標為 ERROR（不是略過）。
4. 每一列呼叫 Stage 2 的 JobSurveyValidator；ERROR 與 WARNING 都要記在該列結果中。
5. 以 (appCode, jobNo) 判斷：不存在 → NEW；存在且內容有差異 → UPDATE；存在且完全相同 → UNCHANGED。同一檔案內重複的 (appCode, jobNo) → 後出現的列標 ERROR「檔案內重複」。
6. 匯入模式 mode：INSERT_ONLY（已存在者標 SKIPPED）、UPSERT（預設，新增或更新）。錯誤處理 onError：ABORT（預設，任一列 ERROR 則整批不寫入）、SKIP_ERRORS（只寫入沒有 ERROR 的列）。整批在同一個交易內。
7. API：POST /api/v1/jobs/import，multipart 參數 file、mode、onError、dryRun(預設 true)。dryRun=true 只回傳預覽不寫入；dryRun=false 才真正寫入並寫一筆 import_batch。前端會在使用者確認後用同一個檔案再送一次 dryRun=false，所以後端不要在伺服器保存暫存狀態。
   回傳：{ batchId(寫入時才有), total, newCount, updateCount, unchangedCount, skippedCount, errorCount, rows:[{rowNo(Excel 列號), status(NEW|UPDATE|UNCHANGED|SKIPPED|ERROR), appCode, jobNo, jobName, errors:[{field,message}], warnings:[{field,message}], changedFields:[中文欄位名...] }] }。UPDATE 列要列出哪些欄位有差異（changedFields）。
8. 同一個活頁簿若有「腳本關聯關係確認」工作表且有資料列，也一併匯入（以 systemName 判斷新增或更新，回傳另一個 scriptConfirmations 區塊的統計）；沒有該工作表或沒有資料列則略過，不報錯。
9. 檔案限制：只接受 .xlsx，大小上限 10MB，超過回 413；工作表找不到「作業資訊調查表」時，退而求其次使用第一個工作表並在回傳加警告。
10. 匯入的 jobType 若不在字典中，只警告「作業類型不在字典」，不阻擋，也不自動新增字典。

【匯出規則】
GET /api/v1/jobs/export：參數同 GET /jobs 的篩選條件（keyword、appCode、folderName、jobType、execHost…），不分頁，輸出 .xlsx（檔名 作業資訊調查表_yyyyMMdd_HHmm.xlsx，HTTP 標頭用 RFC 5987 的 filename*=UTF-8''… 編碼避免中文亂碼）。內容：
- 工作表「作業資訊調查表」：完整重現原表版型——第 1 列標題（合併 A1:Z1）、第 2 列群組表頭（A2:I2、J2:K2、L2:N2、O2:T2、U2:V2、W2 的合併與原表相同；X2:Z2 合併為「補充欄位」）、第 3 列表頭（文字與換行與原表完全一致，X=日曆、Y=需超時告警時長、Z=資源要求）、第 4 列填寫說明列（用 Stage 2 的 field-help 文字）、第 5 列起資料。時間欄寫成 Excel 時間格式（startTime 若為時間段則寫文字）；作業編號一律寫成文字格式（儲存格格式 @）；有換行的欄位開啟自動換行；表頭固定凍結到第 4 列；第 3 列加篩選；欄寬合理（長文字欄位 40~60）；字型選 Microsoft JhengHei（微軟正黑體）。
- 工作表「欄位說明」：與原表相同（第 1 列備註、第 2 列表頭、第 3 列起各欄位含 Control-M 欄位與「雙位字元」Y/N），必填欄位用藍色字標示（依 RequiredFieldsConfig）。雙位字元值：作業群組名稱 N、作業名 N、作業類型 N、作業功能 Y、執行路徑 Y、應用系統代碼 N、執行作業的主機 N、開始時間 N、最晚完成時間 N、迴圈執行 N，執行用戶為「Run as」（照原表）。
- 工作表「腳本關聯關係確認」：第 1 列標題「腳本聯絡關係確認」（合併 A1:D1）、第 2 列表頭、資料列。
另提供 GET /api/v1/jobs/export/template：輸出空白範本（同樣 3 個工作表，主表只有表頭與說明列，不含資料）。

【測試（務必實際執行）】
1. ExcelImportServiceTest：以 docs/作業資訊調查表.xlsx 做 dryRun 匯入，預期 total=5、全部 NEW、errorCount=0；其中作業編號 "0001" 與 "0002" 必須維持文字（不得變成 1、2）；0001SH-FTbackup 的 startTime="01:15"、latestEndTime="02:30"、cyclic=true、cycleCount=5；第 5 筆（CRT_ODS_TABLE）的 execPath 是 3 行文字且保留換行。請把 docs 的檔案複製到 src/test/resources/sample/ 供測試讀取。
2. 往返測試：匯入 → 匯出 → 再匯入（dryRun），第二次必須全部 UNCHANGED。
3. 異常測試：缺必填欄位的列、檔案內重複的 (appCode, jobNo)、latestEndTime 填 25:99、迴圈=Y 但沒填間隔，都要是 ERROR 並指出 Excel 列號與欄位中文名。
4. 匯出檔用 POI 重新讀回，確認合併儲存格與表頭文字與原表一致。

【完成條件】mvn clean package 成功；用 curl 示範 dryRun 匯入範例檔的 JSON 結果與匯出檔案；回報建立的檔案、疑問。
````

**Stage 3 驗收：** 範例檔 dryRun 預覽 5 筆全是 NEW；往返後第二次匯入全部 UNCHANGED；`0001` 沒有變成 `1`。

---

## Stage 4：依賴關係解析、檢查、關係圖與時間軸 API

````text
請繼續 OpsJobServey 專案（先閱讀 CLAUDE.md 並遵守）。這個階段只做後端的「前置/後置作業依賴分析」與「調度時間軸」，並把 Stage 2 預留的 DependencyService.rebuild(jobId) 實作完成。

【背景：資料與規則】
主表每個作業有兩個自由文字欄位：preJobs（前置作業：該作業需要等待的作業）、postJobs（後置作業：依賴該作業的作業）。填法有三種（取自 Excel 範例）：
  (a) 同系統作業名：例如作業 0001SH-FTbackup 的 preJobs = "0002SH-dbupdateIf"，postJobs = "0003SH-mdm_cpm"
  (b) 外部作業（不在本系統）：例如 "台幣主機批次"；欄位說明要求外部作業要註明應用系統
  (c) 群組參照：例如 "作業群組名稱 = JF_NEC_1 \ NEC_ACNT_PB_PB"（等待整個群組）
範例資料的關係：0002SH-dbupdateIf →（後置）0001SH-FTbackup →（後置）0003SH-mdm_cpm，三者互相宣告一致。

job_dependency 表（Stage 1）欄位：job_id、direction(PRE/POST)、dep_type(JOB/FOLDER/EXTERNAL)、related_job_id、related_text。它是衍生資料，每次作業新增/更新/匯入後重建該作業的記錄。

【解析規則（DependencyParser，純函式，必須有完整單元測試）】
1. 以逗號（, ，）、頓號（、）、分號（; ；）、換行 作分隔，trim 後忽略空字串，去重。
2. 每一項依序判斷：
   - 符合 ^作業群組名稱\s*[=＝]\s*(.+)$ → dep_type=FOLDER，related_text=等號後的群組名稱（trim）
   - 否則嘗試用「作業名」完全相符（忽略大小寫與前後空白）：先找同 appCode 的作業，找不到再找其他 appCode（若多筆符合，標為模糊並在檢查結果中產生警告，取第一筆）；找到 → dep_type=JOB，related_job_id=該作業 id
   - 也接受「應用系統代碼:作業名」或「應用系統代碼/作業名」格式（例如 SH:0001SH-FTbackup）指定跨系統作業
   - 其餘 → dep_type=EXTERNAL，related_text 為原文
3. 重建時以「作業」為單位：刪除該作業的 PRE、POST 記錄後重新寫入。另外，當某作業被新增、改名、刪除時，其他作業之前解析成 EXTERNAL 但名稱剛好相符的記錄也要能重新解析：提供 DependencyService.rebuildAll()（全部重建，用於匯入完成後與手動呼叫）。作業軟刪除後，其他作業指向它的 JOB 記錄改回 EXTERNAL 並保留 related_text。

【依賴檢查（DependencyCheckService）】
GET /api/v1/dependencies/check?appCode=（appCode 可空代表全部）回傳 issues 陣列，每筆 {level: ERROR|WARNING|INFO, code, jobId, jobName, message, relatedJobName}：
  - CYCLE（ERROR）：以 JOB 類型的邊建立有向圖（A 的 PRE 含 B ⇒ 邊 B→A；A 的 POST 含 B ⇒ 邊 A→B；兩種來源合併去重），用 Tarjan 或 DFS 找出所有循環，每個循環回報一筆，message 列出循環路徑 A → B → C → A。
  - ONE_SIDED（WARNING）：A 宣告 PRE 含 B，但 B 的 POST 沒有 A（或相反），message 指出哪一邊少寫。
  - AMBIGUOUS（WARNING）：作業名在多個系統中有重複而被模糊對應。
  - UNRESOLVED_FOLDER（WARNING）：FOLDER 參照的群組在 job_survey 中找不到任何作業。
  - NO_TRIGGER（WARNING）：startTime 空白且 preJobs 空白（沒有觸發條件）。
  - TIME_CONFLICT（WARNING）：A 是 B 的前置，但 A 的 latestEndTime 晚於 B 的 startTime（兩者都有明確 HH:mm 時才檢查；跨午夜要正確處理）。
  - EXTERNAL_REF（INFO）：列出被引用的外部作業清單，供確認是否已註明應用系統。
  對範例資料呼叫 check 應該沒有 ERROR；EXTERNAL_REF 會有「台幣主機批次」；第 5 筆的 FOLDER 參照 "JF_NEC_1 \ NEC_ACNT_PB_PB" 會有 UNRESOLVED_FOLDER 警告（因為範例資料沒有該群組）。

【關係圖 API】
GET /api/v1/dependencies/graph?appCode=&folderName=&jobId=&depth=：回傳 {nodes:[{id, jobName, appCode, folderName, jobType, startTime, external:false}], edges:[{from,to,type:JOB|FOLDER|EXTERNAL}], externals:[{label}]}。指定 jobId 時回傳以該作業為中心、上下游各 depth 層（預設 2，最大 10）的子圖；沒有指定則回傳符合 appCode/folderName 的全部作業。邊的方向一律「先執行 → 後執行」。EXTERNAL 與 FOLDER 的節點以 external=true 的虛擬節點表示（id 用 "ext:" 前綴）。
另提供 layered layout 計算（拓撲分層，layer 數字）直接放在 nodes 的 layer 欄位，讓前端不必自己排版；有循環時循環內的節點 layer 設為同層並在 response 加 hasCycle=true。

【時間軸 API】
GET /api/v1/timeline?host=&appCode=&folderName=：
  - 回傳 { lanes:[{host, items:[{jobId, jobName, appCode, startMinute, endMinute, cyclic, cycleLabel, source}]}], unscheduled:[{jobId, jobName, reason}], conflicts:[{host, jobA, jobB, overlapMinutes}] }
  - startMinute：startTime 若是 HH:mm 取該時刻（0~1439）；若是時間段取起點；空白 → unscheduled（reason="無開始時間，由前置作業觸發"）。
  - endMinute：優先用 latestEndTime；沒有則用 startMinute + 平均執行時長（解析 avgDuration：支援「20分鐘」「20分」「20min」「1小時」「1.5小時」「1小時30分鐘」，解析失敗視為未知）；兩者都沒有則 endMinute = startMinute 且 source="僅開始時間"。source 欄位說明 endMinute 來自 latestEndTime / avgDuration / 僅開始時間。
  - 跨午夜（結束早於開始）時 endMinute 加 1440（前端會拆成兩段顯示）。
  - 迴圈作業 cycleLabel 直接帶 cycleInterval 原文。
  - conflicts：同一個 host 內、兩個都有明確時間窗（source 非「僅開始時間」）的作業時間區間重疊者；迴圈作業不列入衝突。

【測試】
- DependencyParserTest：至少 15 個案例（逗號/換行/頓號分隔、全形等號、跨系統指定、重複項、空字串、大小寫）。
- DependencyCheckServiceTest：建立 A→B→C→A 的循環、單向宣告、時間衝突各一個案例；範例 5 筆資料的預期結果（見上）。
- TimelineServiceTest：avgDuration 各種格式解析、跨午夜、迴圈排除衝突。
- 有資料庫環境變數時加整合測試：新增作業後 job_dependency 內容正確；軟刪除被依賴的作業後相關記錄變 EXTERNAL。

【完成條件】mvn clean package 成功；用 curl 對範例資料示範 check、graph（appCode=SH）、timeline 的實際回傳；回報檔案清單與疑問。
````

**Stage 4 驗收：** 範例資料 `check` 無 ERROR、有 `UNRESOLVED_FOLDER`；`graph?appCode=SH` 的 layer 為 0002=0、0001=1、0003=2。

---

## Stage 5：前端骨架、作業清單、作業表單

````text
請繼續 OpsJobServey 專案（先閱讀 CLAUDE.md 並遵守；重點：禁止 CDN、禁止 any、mat-datepicker-toggle 要用 [for]="picker"、表單用 Reactive Forms）。這個階段只做前端的「版面骨架 + 作業清單頁 + 作業新增/編輯頁」，後端 API 已完成（Stage 2）。匯入匯出、關係圖、時間軸、腳本確認留到下一階段，但選單項目要先建好並顯示「建置中」頁面。

【背景：欄位與分組（表單與清單都照此，不可改名）】
作業資料分成 6 個區塊（與 Excel 第 2 列群組表頭一致），共 26 欄：
1. 作業基本資訊：appName 應用系統*、appCode 應用名稱代碼*、folderName 作業群組名稱*、jobNo 作業編號*、jobName 作業名*、jobType 作業類型*（下拉建議 + 允許自由輸入）、description 作業功能（多行）、dataSource 資料來源、dataTarget 資料目標
2. 執行條件：preJobs 前置作業（多行）、postJobs 後置作業（多行）
3. 執行資訊：execPath 執行路徑*（多行、等寬字型）、execHost 執行作業的主機*、runAs 執行用戶*（placeholder：batch(OS用戶) 或 dbrun(DB用戶)）
4. 調度時間：startTime 開始時間（文字輸入，提示 HH:mm 或 HH:mm-HH:mm）、latestEndTime 最晚完成時間（type=time）、cyclic 迴圈執行（slide toggle）、cycleInterval 迴圈間隔、cycleCount 迴圈次數、avgDuration 平均執行時長、alertTimeout 需超時告警時長、calendarName 日曆
5. 異常處理：errorAction 處理措施（多行）、contact 連絡人
6. 備註與其他：remark 備註（多行）、resourceReq 資源要求（多行）
（* 為預設必填；實際必填以 GET /api/v1/meta/field-help 回傳的 required 為準，前端不要寫死）

後端 API（皆為 /api/v1 前綴）：
- GET /jobs?page&size&sort&keyword&appCode&folderName&jobType&execHost&runAsType&cyclic&hasStartTime → 分頁 { content, totalElements, page, size }
- GET /jobs/{id}、POST /jobs、PUT /jobs/{id}（需帶 version）、DELETE /jobs/{id}、POST /jobs/{id}/copy
- GET /jobs/filters → { appCodes:[{appCode,appName}], folders:[], jobTypes:[], hosts:[] }
- GET /dictionaries/job-types、GET /meta/field-help
- 儲存成功回傳含 warnings 陣列；驗證失敗回 ProblemDetail，errors:[{field,message}]；版本衝突回 409。

【請建立】
1. 版面：Angular Material 側邊導覽 + 頂端列。選單：作業清單、新增作業、匯入匯出（建置中）、依賴關係（建置中）、調度時間軸（建置中）、腳本關聯確認（建置中）、欄位說明（建置中）。標題「作業資訊調查表」。繁體中文介面。
2. 路由：/jobs、/jobs/new、/jobs/:id/edit，其餘選單先指向 PlaceholderComponent。路由使用 lazy loading（loadComponent）。
3. 共用：api.service（HttpClient 封裝，統一錯誤處理，把 ProblemDetail 轉成可顯示的訊息）、型別定義 models/job.model.ts（欄位名稱與上表一字不差）、field-help.store（啟動時載入一次 field-help 並快取，供表單的必填判斷與 tooltip 使用）。
4. 作業清單頁 /jobs：
   - 上方篩選列：關鍵字、應用系統（下拉，顯示「代碼 名稱」）、作業群組（下拉；選父層包含子層）、作業類型、主機、執行用戶類型（OS/DB）、迴圈（是/否/全部）、有無開始時間；「清除篩選」按鈕；篩選條件同步到網址 query string，重新整理後保留。
   - 資料表（Material table，水平捲動、標題列固定）：預設顯示欄位為 應用系統、應用名稱代碼、作業群組名稱、作業編號、作業名、作業類型、執行作業的主機、執行用戶、開始時間、最晚完成時間、迴圈；提供「欄位顯示」選單可勾選其他欄位，選擇記在 localStorage（用 try/catch 包起來）。伺服器端分頁與排序。
   - 每列操作：編輯、複製、刪除（刪除前要確認對話框，顯示作業名）；點列展開可看完整內容（多行欄位保留換行）。
   - 空狀態與載入中狀態要美觀；表頭與按鈕文字全部用繁體中文。
5. 作業表單頁（新增與編輯共用同一個元件）：
   - 6 個區塊用 mat-expansion-panel（全部預設展開）或分組卡片，區塊標題同上。
   - 每個欄位旁邊有 ? 圖示，tooltip 顯示 field-help 的說明文字（Excel 欄位說明原文）；有 Control-M 對照的欄位在說明文字後面加「（Control-M：Application）」之類的註記。
   - 必填判斷來自 field-help；顯示紅色星號；欄位驗證：latestEndTime 格式、startTime 格式（HH:mm 或時間段）、cyclic 為 true 時 cycleInterval 必填且 cycleCount 為 ≥1 的整數、cyclic 為 false 時 cycleInterval 與 cycleCount 停用（disabled）並清空。
   - 後端回傳的 errors 要對應顯示在欄位下方；warnings 以黃色提示列顯示在頁面頂端（不阻擋）；409 衝突要提示「資料已被他人修改，請重新載入」並提供重新載入按鈕。
   - 作業類型使用 matAutocomplete，建議清單來自字典，但可輸入字典以外的值。
   - 儲存後回清單並顯示 snackbar；未儲存離開頁面要提示（canDeactivate）。
   - 編輯頁頂端顯示建立者/建立時間/最後修改者/最後修改時間。
6. 樣式：整體要美觀專業（銀行內部系統風格：深藍主色、留白充足、卡片陰影淡）；多行文字欄位使用等寬字型顯示執行路徑；響應式不用做到手機，但 1366px 寬螢幕要完整可用。

【測試與驗證】
- 為 api.service、表單的條件驗證（cyclic 連動）、篩選條件與 URL 同步各寫單元測試（Jasmine/Karma 或專案預設）。
- ng build 必須成功；npm start 後在瀏覽器實際開啟 http://localhost:4200 驗證：能載入清單（需先啟動後端與資料庫的 dev 範例資料）、新增、編輯、複製、刪除各跑一次，並貼出結果說明（若環境無法開瀏覽器，請明說，不要假裝測過）。
- 確認 dist 內與原始碼內都沒有任何外部網址資源（搜尋 fonts.googleapis、cdn、unpkg）。

【完成條件】ng build 成功、單元測試通過；回報建立的元件清單與疑問。
````

**Stage 5 驗收：** 清單能看到 5 筆範例資料；`cyclic` 開關連動迴圈欄位；故意讓 `(SH, 0001)` 重複新增會看到欄位錯誤。

---

## Stage 6：匯入匯出、依賴關係圖、調度時間軸、腳本確認、欄位說明

````text
請繼續 OpsJobServey 專案（先閱讀 CLAUDE.md 並遵守；禁止 CDN、禁止 any、Reactive Forms）。這個階段做前端剩下的 5 個頁面，後端 API 都已完成（Stage 2~4），請把先前的「建置中」頁面換成真正功能。

【背景：後端 API 摘要（皆 /api/v1 前綴）】
匯入匯出（Stage 3）：
- POST /jobs/import（multipart：file、mode=UPSERT|INSERT_ONLY、onError=ABORT|SKIP_ERRORS、dryRun=true|false）→ { batchId, total, newCount, updateCount, unchangedCount, skippedCount, errorCount, rows:[{rowNo, status(NEW|UPDATE|UNCHANGED|SKIPPED|ERROR), appCode, jobNo, jobName, errors:[{field,message}], warnings:[{field,message}], changedFields:[中文欄位名]}], scriptConfirmations:{...統計} }
- GET /jobs/export（帶與清單相同的篩選參數，回傳 xlsx 檔案）、GET /jobs/export/template（空白範本）
依賴與時間軸（Stage 4）：
- GET /dependencies/check?appCode= → issues:[{level(ERROR|WARNING|INFO), code(CYCLE|ONE_SIDED|AMBIGUOUS|UNRESOLVED_FOLDER|NO_TRIGGER|TIME_CONFLICT|EXTERNAL_REF), jobId, jobName, message, relatedJobName}]
- GET /dependencies/graph?appCode=&folderName=&jobId=&depth= → { nodes:[{id,jobName,appCode,folderName,jobType,startTime,external,layer}], edges:[{from,to,type}], externals:[{label}], hasCycle }（邊方向：先執行 → 後執行；layer 已由後端做好拓撲分層）
- GET /timeline?host=&appCode=&folderName= → { lanes:[{host, items:[{jobId,jobName,appCode,startMinute,endMinute(可大於1440表跨午夜),cyclic,cycleLabel,source}]}], unscheduled:[{jobId,jobName,reason}], conflicts:[{host,jobA,jobB,overlapMinutes}] }
腳本關聯關係確認（Stage 2）：
- GET /script-confirmations（分頁+keyword）、POST、PUT /{id}、DELETE /{id}、GET /script-confirmations/coverage → [{appName, confirmed, lastConfirmedAt}]；欄位 systemName 系統名稱*、ownerName 責任人*、confirmedAt 確認時間、remark 備註
欄位說明：GET /meta/field-help → [{field,label,group,required,help,controlM}]

【頁面 1：匯入匯出 /import-export】
- 匯入區：拖放或選擇 .xlsx（只接受 .xlsx，前端先檢查大小 ≤10MB）；選項：匯入模式（新增或更新／只新增）、錯誤處理（有錯誤整批不匯入／略過錯誤列）；按「預覽」→ 呼叫 dryRun=true；顯示統計卡（新增、更新、無變動、略過、錯誤）與明細表（Excel 列號、狀態標籤用顏色區分、應用代碼、作業編號、作業名、錯誤、警告、有差異的欄位）；可依狀態篩選明細；有錯誤列時錯誤欄要完整顯示（欄位中文名 + 訊息）；按「確認匯入」才用同一個檔案送 dryRun=false，成功後顯示結果摘要與「前往作業清單」連結；若 onError=ABORT 且 errorCount>0，確認按鈕要停用並說明原因。
- 匯出區：提供「匯出全部」「依目前篩選匯出」（篩選條件與作業清單頁共用同一個 service/state）與「下載空白範本」；下載檔名用後端 Content-Disposition 的檔名（要正確解碼 filename*=UTF-8''）。

【頁面 2：依賴關係 /dependencies】兩個分頁
- 「檢查結果」：篩選（應用系統、等級）；以等級分組顯示 issues（ERROR 紅、WARNING 橘、INFO 藍），點作業名可開啟該作業編輯頁；每個代碼要有中文說明（CYCLE 循環依賴、ONE_SIDED 單向宣告、AMBIGUOUS 作業名重複模糊對應、UNRESOLVED_FOLDER 找不到群組、NO_TRIGGER 無觸發條件、TIME_CONFLICT 時間衝突、EXTERNAL_REF 外部作業引用）；上方顯示各等級總數；提供「重新檢查」。
- 「關係圖」：用純 SVG 自行繪製（不得引入外部圖形套件、不得使用 CDN）。依後端 layer 由左到右分欄排列，同欄節點垂直均分；節點是圓角矩形，顯示作業名與開始時間，顏色依 appCode 區分；外部/群組節點用虛線框；邊用帶箭頭的曲線，方向先執行 → 後執行；有循環（hasCycle）時循環內的邊用紅色；支援選擇應用系統/群組、以某作業為中心展開 depth 層、滑鼠移到節點時高亮上下游、點節點顯示側邊詳情（作業名、主機、時間、前後置）並可跳到編輯頁；支援滑鼠滾輪縮放與拖曳平移；提供「匯出為 SVG」。

【頁面 3：調度時間軸 /timeline】
- 篩選：主機、應用系統、作業群組。以主機為泳道（lane）、橫軸 00:00~24:00（每小時一格，整點刻度；1 小時 = 固定像素寬，可水平捲動）。每個作業畫成色塊（依 appCode 上色），色塊內顯示作業名（放不下則截斷並在 tooltip 顯示完整資訊：作業名、起訖、來源（latestEndTime/avgDuration/僅開始時間）、迴圈間隔）；endMinute > 1440 的跨午夜作業拆成兩段（今日 23:59 結束 + 次日 00:00 起的剩餘部分，用斜線紋理標示）；迴圈作業以重複小標記或條紋顯示並標註 cycleLabel；僅有開始時間（source=僅開始時間）者畫成菱形標記；同一泳道內重疊的作業要自動錯開成多行（避免文字互相覆蓋）。
- 衝突清單（conflicts）顯示在下方，點一筆會高亮對應的兩個色塊；「未排程作業」清單（unscheduled）顯示 jobName 與原因並可點進編輯。
- 頂端加一條目前時間的紅色垂直線（依使用者電腦時間），整點可點選快速捲動。純 SVG 或 CSS 實作，不引入外部套件。

【頁面 4：腳本關聯確認 /confirmations】
- 左側表格（系統名稱、責任人、確認時間、備註、操作），可新增/編輯（對話框，確認時間使用 Angular Material datepicker + 時間輸入；mat-datepicker-toggle 用 [for]="picker"）/刪除（確認對話框）、關鍵字搜尋、分頁。
- 右側「覆蓋率」卡片：呼叫 coverage，列出每個應用系統是否已有確認紀錄（已確認 / 尚未確認），顯示「已確認 X / 共 Y 個系統」進度；按「未確認」的系統可一鍵帶入新增對話框（systemName 預填）。

【頁面 5：欄位說明 /help】
- 以 field-help 呈現 26 個欄位：分組（作業基本資訊、執行條件、執行資訊、調度時間、異常處理、備註與其他）、欄位中文名、必填標示、Control-M 對應、填寫說明；可搜尋；最上方顯示「藍色欄位為必填項」的說明（我們用紅色星號代替，請在頁面說明）。
- 另附「範例」區塊：用範例資料 0001SH-FTbackup 展示每個欄位怎麼填（資料寫死在前端 constants 即可）。

【共通要求】
- 側邊選單原本標示「建置中」的 5 項都換成上述頁面；全部 lazy loading；錯誤訊息與空狀態都用繁體中文並要美觀；所有表格都有載入中與空資料狀態。
- 圖形元件（關係圖、時間軸）都要有單元測試覆蓋「座標計算」純函式（例如分鐘轉 x 座標、跨午夜拆段、同泳道重疊分行演算法、拓撲分層後的座標排版）。
- ng build 必須成功；啟動後端與前端用 dev 範例資料實際操作各頁一輪（若無法開啟瀏覽器請明說，不要假裝測過）；確認原始碼與 dist 沒有外部網址資源。

【完成條件】ng build 與單元測試通過；回報頁面與元件清單、哪些功能因環境無法實測、疑問。
````

**Stage 6 驗收：** 匯入範例檔預覽 5 筆 NEW；關係圖 SH 系統呈現 0002 → 0001 → 0003；時間軸 192.168.X.1 泳道上 01:15–02:30 與 03:00–03:30 兩個色塊；腳本確認頁顯示 3 個系統尚未確認。

---

## Stage 7：整合測試、離線部署、Control-M 相容性檢查（選配）

````text
請繼續 OpsJobServey 專案（先閱讀 CLAUDE.md 並遵守）。這是最後階段，包含：整合驗證、離線部署文件與設定、選配的 Control-M 相容性檢查。

【背景】
- 本系統用來盤點 Control-M 排程作業；Excel「欄位說明」工作表有「Control-M欄位」與「雙位字元」兩欄：Application=應用系統代碼(N)、Folder=作業群組名稱(N)、Job Name=作業名(N)、Job Type=作業類型(N)、Description=作業功能(Y)、What=執行路徑(Y)、Host/Host Group=執行作業的主機(N)、Run as=執行用戶、From Time=開始時間(N)、To Time=最晚完成時間(N)、Cyclic=迴圈執行(N)。「雙位字元」Y 表示允許中文等雙位元組字元，N 表示不允許。
- 範例資料的作業類型是中文（執行腳本），與「N」的規定衝突，所以相容性檢查只能是「警告」，絕不可阻擋儲存或匯入。
- 部署目標：測試機無法連外網；前端用 ng build 產物配合 nginx，後端用可執行 jar；資料庫是 SQL Server。

【Part A：Control-M 相容性檢查（選配，做完 B、C 後再做）】
1. 後端 GET /api/v1/jobs/controlm-compat?appCode=：對每個作業檢查「雙位字元=N」的欄位（appCode、folderName、jobName、jobType、execHost、startTime、latestEndTime）是否含有非 ASCII 字元，回傳 [{jobId, jobName, field, fieldLabel, value, message}]；另檢查 jobName 長度（> 64 字元警告）與 folderName 的層級數。對範例資料預期：第 1~5 筆的 jobType 都含中文，應有警告；jobName 全部 ASCII 不應有警告。
2. 後端 GET /api/v1/jobs/export/controlm-csv：輸出 UTF-8 with BOM 的 CSV，欄位依序 Application, Folder, Job Name, Job Type, Description, What, Host/Host Group, Run as, From Time, To Time, Cyclic, Interval, Count, Calendar, Time Out Alert, Resource, Predecessor, Successor, Contact（對應 appCode, folderName, jobName, jobType, description, execPath, execHost, runAs, startTime, latestEndTime, cyclic(Y/N), cycleInterval, cycleCount, calendarName, alertTimeout, resourceReq, preJobs, postJobs, contact），欄位內含逗號、換行、雙引號要正確跳脫。
3. 前端「依賴關係」頁新增第三個分頁「Control-M 相容性」，顯示警告清單與「匯出 Control-M CSV」按鈕，頁面上註明這些只是警告。
4. 單元測試覆蓋以上規則。

【Part B：離線部署與設定】
1. backend：application-prod.yml（資料庫連線全走環境變數、Flyway 啟用但不載入 dev 範例資料、logging 輸出到檔案並按日滾動、actuator 只開 health 與 info、關閉 springdoc 的 swagger-ui 或以設定開關控制預設關閉）；mvn clean package 產出 OpsJobServey-backend.jar；提供 start.sh 與 start.bat（設定環境變數、java -jar、UTF-8：-Dfile.encoding=UTF-8）。
2. frontend：ng build --configuration production；提供 nginx.conf 範例：靜態檔放 /usr/share/nginx/html 或 Windows 資料夾、try_files $uri $uri/ /index.html、/api/ 反向代理到 http://127.0.0.1:8080、client_max_body_size 20m（匯入 Excel 用）、gzip 開啟、資源檔快取。
3. docs/部署手冊.md（繁體中文）：環境需求、建立資料庫與權限（只給應用帳號 db_datareader/db_datawriter/db_ddladmin 或 Flyway 需要的最小權限，並說明為何 Flyway 需要 DDL 權限）、設定環境變數、啟動順序、防火牆開放的埠（80 或 8080 對外，後端 8080 只允許本機或 nginx）、常見問題（連不到資料庫、中文亂碼、nginx 重新整理 404、上傳 Excel 413、Windows 防火牆）、備份建議（備份資料庫即可）、升級流程（先備份、換 jar、換 dist、Flyway 自動升級）。
4. 離線建置說明：列出在有網路的機器上如何預先下載 Maven 依賴（mvn dependency:go-offline）與 npm 依賴（npm ci，打包 node_modules 或使用內部 registry）後，搬到無外網的機器建置的步驟。

【Part C：整合驗證（必做）】
1. 在有資料庫的環境（若 Claude Code 這台沒有 SQL Server，請明說無法執行，並把驗證步驟寫進 docs/驗收清單.md 讓我手動跑）依序驗證：空資料庫啟動 → Flyway 建表 → 匯入 docs/作業資訊調查表.xlsx（5 筆 NEW）→ 清單可查到 → 依賴檢查無 ERROR → 時間軸有資料 → 匯出 → 再匯入全部 UNCHANGED → 軟刪除 → 重新新增同鍵成功。
2. 整理 docs/驗收清單.md：每個功能一條可勾選項目（作業 CRUD、複製、篩選、樂觀鎖衝突、匯入預覽、匯入確認、匯出版型與原表一致、依賴檢查、關係圖、時間軸、腳本確認、欄位說明、離線資源檢查）。
3. 掃描：原始碼、dist、nginx.conf 中不得出現外部網址資源（fonts.googleapis、cdn、unpkg、jsdelivr），把掃描指令與結果貼在回報中。
4. 執行 mvn clean verify 與 ng test --watch=false --browsers=ChromeHeadless（若環境沒有 Chrome 請說明）並貼出摘要。

【完成條件】三個 Part 都完成；回報：哪些項目已實測、哪些因環境限制只寫了清單、遺留問題。
````

---

## 附錄 A：我需要你確認的設計問題

這些在 Excel 裡看不出答案，我先用預設做法（見 0.1）。答案不同的話，請在對應 Stage 貼上前先改指令：

| # | 問題 | 預設做法 | 影響到哪個 Stage |
|---|---|---|---|
| 1 | 必填欄位到底是哪些（藍色欄位）？ | 基本資訊前 6 欄 + 執行路徑、主機、執行用戶 | 1、2、3、5（改 `RequiredFieldsConfig` 即可） |
| 2 | 需要登入與權限嗎（例如只有責任人能改自己系統的作業，或需要主管覆核）？ | 不做登入，不做覆核 | 若要做，建議在 Stage 2 前先加一個 Stage 做 AD/LDAP 與角色 |
| 3 | 「前置作業／後置作業」是否會統一格式（例如強制 `應用代碼:作業名`）？ | 容忍自由文字，用解析規則推斷 | 4 |
| 4 | 開始時間的「時間段」是什麼語意（可執行區間，還是固定觸發時間）？ | 視為區間，取起點畫時間軸 | 4、6 |
| 5 | 一個作業一天跑多次時，「迴圈」與「日曆」要不要精確排程？ | 只存文字，不做排程模擬 | 4 |
| 6 | 「腳本關聯關係確認」的實際用途（每系統一筆？還是每支腳本一筆？） | 每個系統一筆（系統名稱、責任人、確認時間、備註） | 2、6 |
| 7 | 專案資料夾、package、資料庫名稱 | `OpsJobServey`、`com.company.opsjobsurvey`、`OpsJobSurvey` | 0、1 |

## 附錄 B：每段失敗時的快速處置

| 症狀 | 處置 |
|---|---|
| Claude Code 一次做太多、跑去改別的檔案 | 回覆：「請回到 CLAUDE.md 第 13 條，只做這個 Stage 指定的內容，多做的部分請還原」 |
| 編輯檔案時 `old_text` 對不上 | 要求它先重新讀取該檔案、縮小比對範圍，不要整檔覆寫（CLAUDE.md 第 11 條） |
| Hibernate 出現 `UnsupportedOperationException: ImmutableCollections` | 檢查 Entity 是否用了 `List.of()`，改成 `new ArrayList<>()`（CLAUDE.md 第 4 條） |
| Angular 出現 `Can't bind to 'forDatepicker'` | 改成 `<mat-datepicker-toggle [for]="picker">` |
| 範例匯入後作業編號變成 `1`、`2` | Stage 3 的作業編號處理（儲存格以文字讀取、補零警告）沒做對，貼回該段要求重做並用 `0001` 做單元測試 |
| 匯出的 Excel 在 Excel 開啟中文亂碼或版型跑掉 | 要求它用 POI 重新讀回比對合併儲存格與表頭（Stage 3 測試第 4 點） |


mvn spring-boot:run "-Dspring-boot.run.profiles=dev"

ng serve




前端frontend名稱改為OpsJobServey，後端backend名稱改為OpsJobServeyApi

資料庫改用：AiServiceReviewForm資料庫

作業清單畫面，每筆資料最左邊加上數字的編號

產生使用者操作手冊，畫面美觀，要有圖















