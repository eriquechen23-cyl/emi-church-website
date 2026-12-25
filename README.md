# EMI 高雄教會

以 Angular 和 SCSS 製作的繁體中文靜態宣傳網站，包含教會簡介、性別友善與多元共融理念、聚會資訊及初次來訪問答。

## 線上網站

**[前往 EMI 高雄教會網站](https://eriquechen23-cyl.github.io/emi-church-website/)**

[![GitHub Pages 部署狀態](https://github.com/eriquechen23-cyl/emi-church-website/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/eriquechen23-cyl/emi-church-website/actions/workflows/deploy-pages.yml)

網站已透過 GitHub Pages 上線，使用 HTTPS 公開瀏覽。

## 在本機預覽

使用 Node.js 24 與 npm。安裝依賴後啟動開發伺服器。

```sh
npm ci
npm start
```

伺服器啟動後，請在瀏覽器開啟 <http://localhost:4200>。`src/app/app.html` 是 Angular 元件範本，直接用 `file://` 開啟會顯示範本語法，也無法載入完整樣式和互動功能。

執行 `npm run build` 產生正式版，靜態檔案位於 `dist/emi-church/browser`。

## 更新教會資訊

- 在 `src/app/church-info.ts` 更新 EMI 高雄的主日時間、地址、交通與官方連結。
- 首頁內容在 `src/app/home.html` 與 `src/app/home.ts`。各分頁資料在 `src/app/primary-pages.ts`、`src/app/ministry-pages.ts` 與 `src/app/faith-pages.ts`。
- 講道、活動、各地教會、交通與信仰告白皆為站內分頁。原站的報名表改為站內參與說明，再由訪客透過各教會官方 LINE 聯繫。分頁用到的圖片與海報存於 `public/images/pages`。
- 網站採用 EMI 提供的 Logo。教會照片從原站擷取並縮圖，放在 `public/images/kaohsiung`。[EMI 高雄教會原站](https://www.emitaiwan.org/copy-of-%E5%8F%B0%E4%B8%AD%E6%95%99%E6%9C%83)
- 主日地址採用繁中原站列出的資訊。原站英文版本提到搬遷，兩個版本的地址資訊有出入，網站因此提供官方 LINE 供訪客確認。[繁中原站](https://www.emitaiwan.org/copy-of-%E5%8F%B0%E4%B8%AD%E6%95%99%E6%9C%83) [英文原站](https://www.emitaiwan.org/en/copy-of-%E5%8F%B0%E4%B8%AD%E6%95%99%E6%9C%83)

## GitHub Pages 自動部署

專案透過 `.github/workflows/deploy-pages.yml` 自動建置及發布。

| 設定 | 值 |
| --- | --- |
| 正式分支 | `main` |
| 發布來源 | GitHub Actions |
| 建置環境 | Node.js 24 |
| 建置命令 | `npm run build -- --base-href /emi-church-website/` |
| 建置輸出目錄 | `dist/emi-church/browser` |

每次推送程式碼至 `main` 分支，就會自動建置並更新網站。也可從 [GitHub Actions](https://github.com/eriquechen23-cyl/emi-church-website/actions/workflows/deploy-pages.yml) 手動執行部署及查看執行結果。

## 從 GitHub 部署到 Cloudflare Pages（替代方案）

將專案原始碼和 `package-lock.json` 推到 GitHub。到 Cloudflare 的 **Workers & Pages** 建立 **Pages** 專案，匯入 GitHub repository，選擇正式發布的分支並填入以下設定。

| 設定 | 值 |
| --- | --- |
| 正式分支 | `main`（如果是其他分支，選擇該分支） |
| 建置命令 | `npm run build` |
| 建置輸出目錄 | `dist/emi-church/browser` |
| 根目錄 | 保持空白（repo 根目錄） |
| 建置環境變數 | `NODE_VERSION=24` |

部署完成後可先透過 Pages 提供的 `*.pages.dev` 網址預覽。此專案的輸出目錄以 Angular 的實際建置結果為準。[Cloudflare Pages Git 整合說明](https://developers.cloudflare.com/pages/get-started/git-integration/)

Cloudflare Pages 會使用根目錄的 `index.html` 解析 Angular 站內網址，包括直接開啟或重新整理子頁。[Cloudflare Pages 靜態路由說明](https://developers.cloudflare.com/pages/configuration/serving-pages/#single-page-application-spa-rendering)

## 綁定自己的網域（Cloudflare Pages）

取得網域後，先在 Pages 專案的 **Custom domains** 加入要使用的網域。若使用子網域且繼續由既有的 DNS 服務代管，請按 Cloudflare 顯示的設定新增 CNAME，指向 Pages 提供的網址。若要使用根網域，Cloudflare Pages 需要由 Cloudflare 管理該網域的權威 DNS。[Cloudflare Pages 自訂網域說明](https://developers.cloudflare.com/pages/configuration/custom-domains/)
