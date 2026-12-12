<p align="center">
  <img src="client/src/assets/images/logo.png" alt="SkiNet 標誌" width="260">
</p>

<h1 align="center">SkiNet</h1>

<p align="center">
  以 Angular 21 與 ASP.NET Core 10 打造的雪上運動裝備目錄，並以單一 Docker Image 提供服務。
</p>

<p align="center">
  <a href="https://github.com/carpmhw/skinet/actions/workflows/docker-image.yml"><img alt="Docker Image CI" src="https://github.com/carpmhw/skinet/actions/workflows/docker-image.yml/badge.svg"></a>
  <a href="https://github.com/carpmhw/skinet/actions/workflows/client-dependencies.yml"><img alt="Client dependency validation" src="https://github.com/carpmhw/skinet/actions/workflows/client-dependencies.yml/badge.svg"></a>
</p>

<p align="center">
  <img alt="Angular 21" src="https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white">
  <img alt="TypeScript 5.9" src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white">
  <img alt="RxJS 7" src="https://img.shields.io/badge/RxJS-7-B7178C?logo=reactivex&logoColor=white">
  <img alt="Bootstrap 5" src="https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white">
  <img alt="Font Awesome" src="https://img.shields.io/badge/Font_Awesome-icons-538DD7?logo=fontawesome&logoColor=white">
</p>

<p align="center">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white">
  <img alt="ASP.NET Core 10" src="https://img.shields.io/badge/ASP.NET_Core-10-512BD4?logo=dotnet&logoColor=white">
  <img alt="C#" src="https://img.shields.io/badge/C%23-14-239120?logo=csharp&logoColor=white">
  <img alt="EF Core 10" src="https://img.shields.io/badge/EF_Core-10-512BD4?logo=dotnet&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white">
  <img alt="Swagger" src="https://img.shields.io/badge/Swagger-dev_only-85EA2D?logo=swagger&logoColor=black">
</p>

<p align="center">
  <img alt="xUnit" src="https://img.shields.io/badge/xUnit-2.9-5E1F87?logo=dotnet&logoColor=white">
  <img alt="Vitest 4" src="https://img.shields.io/badge/Vitest-4-6E9F18?logo=vitest&logoColor=white">
  <img alt="Playwright 1.65" src="https://img.shields.io/badge/Playwright-1.65-2EAD33?logo=playwright&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white">
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-Tunnel_%7C_Pages-F38020?logo=cloudflare&logoColor=white">
  <img alt="Hono" src="https://img.shields.io/badge/Hono-4-E36002?logo=hono&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-CI-2088FF?logo=githubactions&logoColor=white">
</p>

SkiNet 是一個精簡的電子商務範例，示範乾淨的 ASP.NET Core API、以 EF Core 實作的規格（Specification）與儲存庫（Repository）模式，以及 Angular SPA。API 與前端在同源下提供，並打包成單一應用程式 Image；SQLite 資料存放於 Docker Volume。另一個獨立的選用 `cloudflared` 容器可透過 Cloudflare Quick Tunnel 發佈應用程式，適合短期測試部署。

## 重點特色

- **單一 Image、同源提供** — Angular、`/api/*` 與 `/images/*` 都由同一個 ASP.NET Core 程序在連接埠 `8080` 提供。
- **商品目錄 API** — 支援分頁、品牌／類型／價格區間篩選、名稱搜尋與價格排序；價格在資料庫分頁前篩選，總筆數使用同樣條件。
- **商品目錄** — 瀏覽商品卡片、搜尋、單選品牌／類型與最低／最高價格篩選、價格排序與分頁，並可開啟獨立詳情頁。
- **訪客購物車** — 從詳情頁加入商品，在 `/cart` 調整數量與移除；同商品上限 99 件，導覽顯示總件數，金額由當次 API 商品價格計算。
- **商品收藏清單** — 列表與詳情可收藏／取消，在 `/favorites` 集中查看及移除，導覽同步計數；只在同一瀏覽器、同一 origin 保存商品 ID，最新價格與圖片仍由 API 取得。載入失敗可逐項重試，商品無法取得不會自動刪除收藏；儲存不可用時僅保留當次操作並顯示警告。不含會員或跨裝置／多分頁即時同步。
- **最近瀏覽商品** — 詳情成功載入後記錄最近12件唯一商品，重複瀏覽移到最前；在 `/recently-viewed` 查看最新商品資料、逐項重試或清除全部紀錄。僅在同一瀏覽器、同一 origin 保存 ID，不保存網址、時間戳或商品價格；查看清單不重排紀錄，不直接加入購物車或收藏。不含會員、追蹤分析或跨裝置／多分頁即時同步；共用裝置上的其他使用者也可能看到。清除儲存失敗仍清空本次畫面，並明示重新整理後可能再次出現。顯示商品仍會使用既有 API 及其存取日誌。
- **商品比較** — 從列表／詳情選取最多3件，依選取順序在 `/compare` 並排查看圖片、最新價格、品牌、類型與介紹；第4件會提示先移除，不自動替換。可逐欄移除、清空及重試失敗查詢，404保留選取。**比較只限當次操作，跨頁保留、重新整理清空**，不使用 localStorage／sessionStorage，不含分享或會員同步。比較查詢不記錄最近瀏覽，亦不直接加入購物車或收藏；手機表格可橫向捲動。
- **安全的正式環境預設值** — Swagger 與刻意觸發錯誤的端點僅在 Development 環境提供；未知 API 路由維持 `404`，不會退回 SPA。
- **根路徑相對圖片** — 商品圖片網址如 `/images/products/sb-ang1.png` 可適用於任何主機名稱，包括隨機的 Quick Tunnel 網址。
- **SQLite 持久化** — 啟動時執行 EF Core 移轉與種子資料寫入；資料庫存放於掛載到 `/data` 的具名 Volume。
- **選用 Quick Tunnel** — 需主動啟用的 Compose overlay，並具備 Cloudflare Email PIN 保護。
- **選用公開 Pages** — 已備妥 Pages Functions 商品／圖片同源代理與獨立 Named Tunnel Compose；後端 Access 僅接受指定 Service Token，不要求訪客 PIN。實際 Cloudflare 部署尚未執行。
- **已測試** — 包含 xUnit 整合測試，以及驗證 HTML、JSON、圖片、API 404 與 SQLite 持久化的容器冒煙測試。

## 技術堆疊

| 層級 | 技術 |
|---|---|
| 前端 | Angular 21、Bootstrap 5、ngx-bootstrap、Font Awesome |
| API | ASP.NET Core 10、AutoMapper、Swashbuckle |
| 資料 | EF Core 10、SQLite、規格與儲存庫模式 |
| 測試 | xUnit、`Microsoft.AspNetCore.Mvc.Testing`、WebApplicationFactory |
| 執行環境 | 多階段 Docker 建置、Docker Compose、選用 Cloudflare Quick Tunnel |

## 架構

```mermaid
flowchart LR
  browser[瀏覽器] -->|HTTPS| tunnel[Cloudflare Quick Tunnel<br/>選用]
  tunnel -->|HTTP :8080| app[skinet 容器]
  browser -.->|HTTP 127.0.0.1:5000| app
  app --> spa[Angular SPA]
  app --> api[ASP.NET Core API]
  app --> images[/images 靜態檔案/]
  app --> db[(SQLite<br/>/data/skinet.db)]
```

| 路由 | 提供者 |
|---|---|
| `/`、`/assets/*`、客戶端路由 | 複製到 `wwwroot` 的 Angular 建置產物 |
| `/api/products`、`/api/products/{id}`、`/api/products/brands`、`/api/products/types` | ASP.NET Core 控制器 |
| `/images/products/*` | `API/wwwroot/images` 靜態檔案 |
| `/swagger` | 僅 Development |
| `/api/buggy/*` | 僅 Development |

## 開始使用

### 前置需求

- [.NET SDK 10](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) 22 或 24，搭配 npm 10+
- [Docker](https://docs.docker.com/get-docker/) 與 Docker Compose v2+（容器化流程）

### 使用 Docker 執行（建議）

```bash
git clone <repo-url> && cd skinet
docker compose up -d --build

curl -i http://127.0.0.1:5000/
curl -i 'http://127.0.0.1:5000/api/products?pageSize=5'
```

應用程式只發佈於 `127.0.0.1:5000`，不會暴露在公開網路介面。升級、備份、回復與疑難排解請參閱 [DEPLOY.md](DEPLOY.md)。

### 使用 GHCR Image

GitHub Actions 會為 `dev`、`master` 與 `v*` tag 建置 `linux/amd64` Image，並發佈到 `ghcr.io/carpmhw/skinet`；PR 只建置，不會推送。可用 tags 包含 `dev`、`master`、`1.2.3`、`1.2` 與 `sha-<short>`；推送 `v1.2.3` git tag 會產生不帶 `v` 前綴的 Image tag。

```bash
# private package 需先登入；public package 可省略
# 先建立具 read:packages 權限的 PAT，並放入 GHCR_TOKEN
export GHCR_TOKEN='<your-pat>'
echo "$GHCR_TOKEN" | docker login ghcr.io -u '<github-user>' --password-stdin

export SKINET_IMAGE='ghcr.io/carpmhw/skinet:sha-<short>'
docker compose pull skinet
docker compose up -d --no-build
```

正式部署請優先使用不可變的 `sha-` tag；`dev` 與 `master` 會隨分支更新。完整登入、visibility 與回復說明見 [DEPLOY.md](DEPLOY.md)。

### 公開 Pages ＋ Named Tunnel（選用）

Angular 可部署到 Pages，繼續呼叫 `/api/` 與 `/images/`；Functions 用伺服器端 Secret 連到 Access 保護的 `https://api.example.com`。實際 hostname 與憑證部署時填入，不能放進 Angular environment。

- Pages runtime 範例：[`client/.dev.vars.example`](client/.dev.vars.example)。
- 後端範例：[`.env.named.example`](.env.named.example)、[`docker-compose.named.yml`](docker-compose.named.yml)；與舊 Quick Tunnel 配置分開使用，預設不公開任何 port。
- 代理只公開商品查詢與指定圖片的 GET／HEAD，不是通用反向代理或防爬機制。
- Preview 預設不設定 production credentials，商品請求會回 `503`；Functions（包括圖片）受配額限制。
- 前端 origin 改變時，原本 localStorage 購物車不會自動搬移。

設定、Volume 保留、Access 政策與遠端驗收見 [部署指南](DEPLOY.md#公開-pages-與-named-tunnel)；配置準備不等於已上線。

### 本機執行

啟動 API：

```bash
dotnet restore
dotnet run --project API
# API：https://localhost:5001（HTTP：http://localhost:5000）
```

在另一個終端機啟動 Angular 開發伺服器：

```bash
cd client
npm ci

# 開發伺服器預期 TLS 檔案位於 client/ssl/
mkdir -p ssl
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout ssl/server.key -out ssl/server.crt -days 365 \
  -subj "/CN=localhost"

npm start
# UI：https://localhost:4200
```

> [!NOTE]
> `client/ssl/` 已列入 gitignore。憑證只需產生一次，或改用你自己的憑證。開發環境會讓 Angular 指向 `https://localhost:5001/`，而 API 允許 `https://localhost:4200` 來源。開發伺服器也會將 `/images` 代理到 API，因此根路徑相對的商品圖片可在本機開發時正常顯示。

## 設定

| 設定 | 預設值 | 說明 |
|---|---|---|
| `ConnectionStrings:DefaultConnection` | `Data source=skinet.db` | 在 Docker 中以 `ConnectionStrings__DefaultConnection` 覆寫 |
| `ASPNETCORE_URLS` | 舊版 Image 為 `http://+:80`，單一 Image 為 `http://+:8080` | Compose 設為 `8080` |
| `ASPNETCORE_ENVIRONMENT` | Compose 中為 `Production` | Swagger 與 buggy 端點僅在 `Development` 啟用 |
| `TUNNEL_ALLOWED_EMAIL` | — | 允許通過 Quick Tunnel 的電子郵件地址，以逗號分隔 |

Docker 使用 `Data source=/data/skinet.db`；Compose Volume `skinet-data`（實際名稱通常為 `skinet_skinet-data`）會掛載到 `/data`。`.env` 已列入 gitignore；請從 [`.env.example`](.env.example) 開始設定。

## API 參考

| 方法 | 端點 | 說明 |
|---|---|---|
| `GET` | `/api/products` | 分頁商品目錄。查詢參數：`pageIndex`、`pageSize`（預設 `6`，上限 `50`）、`brandId`、`typeId`、`search`、`sort`（`priceAsc`、`priceDesc`）、`minPrice`、`maxPrice` |
| `GET` | `/api/products/{id}` | 單一商品；找不到時回傳 `404` |
| `GET` | `/api/products/brands` | 商品品牌 |
| `GET` | `/api/products/types` | 商品類型 |
| `GET` | `/images/products/{file}` | 商品圖片 |

```bash
curl 'http://127.0.0.1:5000/api/products?pageSize=1&sort=priceAsc'
```

```json
{
  "pageIndex": 1,
  "pageSize": 1,
  "count": 18,
  "data": [
    {
      "id": 8,
      "name": "Green React Woolen Hat",
      "description": "Suspendisse dui purus, scelerisque at, vulputate vitae, pretium mattis, nunc. Mauris eget neque at sem venenatis eleifend. Ut nonummy.",
      "price": 8,
      "pictureUrl": "/images/products/hat-react1.png",
      "productType": "Hats",
      "productBrand": "React"
    }
  ]
}
```

Swagger 僅在 Development 環境提供，網址為 `https://localhost:5001/swagger`。

### 價格區間篩選

- 在商品篩選區輸入最低／最高價格，可只填一邊；按「套用價格」或在表單內按 Enter 才查詢並回第1頁。尚未送出的草稿不影響列表或詳情連結。
- 單位為新臺幣，允許 `0` 至 `99,999,999.99`、最多兩位小數，包含上下界；相等上下界合法。接受前導零、兩端空白；不接受正負號、千分位、貨幣符號、科學記號或三位小數，不自動四捨五入或交換反轉範圍。
- `minPrice`／`maxPrice` 缺省或空白代表該側不限；`0` 不等於不限。直接 API 非法價格回既有驗證 JSON `400`。非價格參數語意維持不變，明確空 `search` 仍回 `400`，不限搜尋請省略 `search`。
- 草稿錯誤保留已套用結果並顯示「價格尚未套用」；**無效價格網址不查全部商品**，而是停止列表請求、保留輸入並引導修正或清除。
- 「清除價格」只清價格、保留其他已套用條件並回第1頁；「清除條件」清除全部。合法價格與頁碼保存在網址，分頁、重整、前進／返回及詳情返回皆可還原。

```text
/shop?minPrice=19.99&maxPrice=200&sort=priceAsc
/api/products?minPrice=19.99&maxPrice=200&sort=priceAsc&pageSize=6
```

**啟用順序：先更新 API，再更新前端／Pages。** 舊 API 可能回 `200` 卻忽略價格，不能只以 HTTP 成功驗收；需依實際商品驗證單邊、相等、小數端點、範圍外排除及分頁前 `count`。既有代理直接轉送 query，無需擴增允許路徑或改 Cloudflare 保護規則。本次程式變更未部署。

篩選區會同步使用者手動收合的狀態；之後遇到非法價格網址或被擋下的操作會重新展開。價格流程已在本機 Chromium（桌面 1280px 與 375px）以瀏覽器測試驗證，讀屏朗讀仍未驗收。

## 測試

```bash
# .NET 單元與整合測試
dotnet test skinet.sln -c Release

# Angular lint、單元測試與正式建置
cd client
npm run lint
npm test -- --watch=false
npm run build -- --configuration production

# 真實瀏覽器回歸測試（需 .NET SDK；首次先安裝 Chromium）
npx playwright install chromium
npm run check:e2e
npm run e2e:browser
cd ..

# 容器冒煙測試（先建置 Image）
docker build -t skinet:local -f Dockerfile .
./scripts/docker-smoke-test.sh skinet:local
```

冒煙測試會檢查 `/`、`/shop`、`/shop/1`、`/cart`、`/api/products`、`/images/products/*`、不存在的 `/api` 路由，以及容器重建後 SQLite 是否透過 Volume 標記保持持久化。HTML fallback 檢查不等同於瀏覽器的購物車操作驗收。

`npm run e2e:browser`（或直接 `npx playwright test`）每次都會先產生正式建置，再由 Playwright（`@playwright/test` 1.65.1、Chromium revision 1255）啟動實際 API。前端與商品圖片放在暫存 webroot，資料庫使用暫存 SQLite，正常結束、按 Ctrl-C、測試執行中關閉終端機、Playwright 異常結束或準備檔案失敗時都會清除，不寫入 `API/wwwroot` 或 repo 內的資料庫；關閉終端機與 Playwright 異常結束時，是由伺服器腳本偵測到 Playwright 已結束而自行收掉。只有 API 超過 10 秒仍未關閉而被強制終止時不保證清除。這時 `/tmp` 可能留下 `skinet-e2e-*`，可手動刪除；若下次執行回報 5199 已被佔用，請先結束殘留的 `dotnet` 程序。測試檔的型別檢查請執行 `npm run check:e2e`。目前涵蓋價格篩選：Enter 送出、錯誤焦點、非法網址阻擋、分頁／詳情／上一頁保留、Tab 順序與 375px 無水平溢出；非法價格網址會確認不送出商品請求、不搶焦點。選品工具涵蓋：收藏、最近瀏覽、購物車重新整理後保留，移除或清除後清空；購物車數量與小數金額計算；比較最多3件、依選取順序排列、重新整理後清空且不寫入 storage；375px 四頁無水平溢出、比較表格可用方向鍵橫向捲動（這兩項只在 375px 的 mobile project 執行）。儲存失敗、資料毀損、商品下架與多分頁同步只有單元測試。只驗證 DOM 的 aria 與焦點，不代表讀屏實際朗讀；未納入 CI。

### 購物車的保存與價格

- 只從詳情頁每次加入一件；在購物車調整為 1–99 件或明確移除，不代表已預留庫存。
- localStorage 的 `skinet.cart.v1` 只保存商品 ID 與數量，不保存價格；每次進入 `/cart` 重新向 API 取得商品資料。部分商品下架或載入失敗時保留項目，但不顯示完整總額。
- 內容僅適用於同一瀏覽器、同一網站 origin；不提供跨裝置或跨分頁同步。清除網站資料或 Quick Tunnel 換網址後，無法沿用原網址的購物車。
- 儲存資料壞損會提示並以空車開始；瀏覽器拒絕儲存或空間不足時仍可暫時操作，但會警告重新整理後可能遺失。
- 此為示範購物車，金額不含運費，沒有結帳或付款。未來真正交易必須由後端重新計算並驗證價格。

### CI 與 Image 發佈閘門

`.github/workflows/docker-image.yml` 是自動驗證入口：送往 `dev`／`master` 的 PR、推送至這兩個分支或 `v*` tag，以及手動觸發都會執行完整流程，不以變更路徑略過檢查。

1. 平行執行前端與後端驗證：前端呼叫可重用的 `client-dependencies.yml`，執行 lint、單元測試、Production Build 與正式／全部依賴安全掃描；後端執行 .NET 10 Release 建置與測試。
2. 兩者成功後建置並載入 `linux/amd64` Image，執行上述容器冒煙與 SQLite 持久化測試。
3. 全部通過後，只有非 PR 且位於 `dev`、`master` 或 `v*` tag 的執行才會登入並發佈 GHCR。PR 與手動選擇其他分支時只驗證，不推送 Image。

前端 workflow 亦保留獨立手動驗證入口。CI 不自動部署、不建立 Cloudflare Tunnel，也不取代 Email PIN、外網 HTTPS 與實際瀏覽器的手動驗收。

## 部署

一般部署為一個應用程式容器加上一個持久化 Volume：

```bash
docker compose up -d --build
```

若使用 CI 建置的 Image，請改用上方「使用 GHCR Image」的 `SKINET_IMAGE` 流程。若要透過 Cloudflare Quick Tunnel 對外提供：

```bash
cp .env.example .env
# 在 .env 設定 TUNNEL_ALLOWED_EMAIL

docker compose -f docker-compose.yml -f docker-compose.tunnel.yml up -d --build
docker compose -f docker-compose.yml -f docker-compose.tunnel.yml logs --tail=100 cloudflared
```

> [!WARNING]
> Quick Tunnel 僅供測試使用。Tunnel 重新啟動後網址會改變，不提供可用性保證，同時請求數有上限，且不支援 SSE。請保持 Email PIN 保護啟用，並切勿直接暴露 `80`、`443` 或 `5000` 連接埠。

完整 VPS 部署流程、備份／還原指令、舊版回復路徑與疑難排解請參閱 [DEPLOY.md](DEPLOY.md)。

## 專案結構

```text
API/              ASP.NET Core Web API、控制器、中介軟體、SPA 託管
API.Tests/        xUnit 單元與整合測試
Core/             實體、儲存庫介面、規格
Infrastructure/   EF Core context、儲存庫、移轉、種子資料
client/           Angular 21 SPA
scripts/          Docker 冒煙與 SQLite 持久化測試
Dockerfile        Angular + .NET 多階段 Image
docker-compose.yml
docker-compose.tunnel.yml
DEPLOY.md         部署、備份與回復指南
```

## 資料與持久化

- 資料庫位於容器內的 SQLite 檔案 `/data/skinet.db`。
- 啟動時 API 會套用 EF Core 移轉，並在資料表為空時寫入品牌、類型與商品種子資料。
- 種子資料包含 18 個商品、6 個品牌與 4 個類型。
- 容器重建會保留具名 Volume；`docker compose down -v` 會刪除它。例行部署請勿使用 `down -v`。

## 安全性說明

- Swagger 與 `BuggyController` 僅限 Development 環境使用。
- 未知的 `/api/*` 路徑，以及 `/swagger` 與 `/swagger/*`，即使在 Production 也會回傳 `404`；SPA fallback 不會把它們變成 `200 HTML`。
- API 回傳根路徑相對的圖片網址，並拒絕路徑穿越、反斜線、絕對 URL 與危險 scheme。
- Production 不會在容器內執行 HTTP 到 HTTPS 的重新導向；TLS 由 Cloudflare Tunnel 終止。
- CORS 僅限本機開發用的 `https://localhost:4200`；單一 Image 部署為同源，不需要放寬。
- 切勿提交 `.env`、資料庫檔案、憑證或 Tunnel token。

## 已知限制

- Quick Tunnel 是 POC 機制，不是正式環境入口。
- SQLite 為單節點；此範例未實作複寫或多實例共用。
- Angular UI 提供商品目錄與瀏覽器購物車；尚未實作會員驗證、庫存預留、結帳、付款與訂單流程。
- 價格以新臺幣（TWD）顯示，沿用種子資料數值，未做匯率換算；部分商品描述仍是拉丁文佔位文字，僅供展示。
- Quick Tunnel、Email PIN 與 HTTPS 的外部驗證需要可連線 Cloudflare 的部署環境，並以瀏覽器手動測試。

## 參考資源

- [Learn to build an e-commerce app with .NET Core and Angular](https://www.udemy.com/course/learn-to-build-an-e-commerce-app-with-net-core-and-angular/) — 本專案所依據的 Udemy 課程。
