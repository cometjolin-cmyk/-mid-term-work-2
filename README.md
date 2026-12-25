# Micro-Sync 專案微同步

給專題生和指導教授用的進度回報工具：學生拍照加一行文字，教授快速通過或退回。

## 功能

- 學生端：拍照、寫短文字、送出進度
- 教授端：通過，或附上一行原因退回
- 三階段進度條：提案對焦、實作推進、交付結案
- 時間軸自動整理紀錄，並可匯出成果週報
- 可切換寬螢幕和手機模擬畫面

## 開始使用

需要 Node.js 20 以上。

```bash
git clone https://github.com/cometjolin-cmyk/-mid-term-work-2.git ./mid-term-work-2
cd ./mid-term-work-2
npm install --legacy-peer-deps
npm run dev
```

打開 http://localhost:3000 。

`--legacy-peer-deps` 不能省，否則套件版本衝突，安裝會失敗。

建置正式版本：`npm run build`，結果在 `dist/`。

## 怎麼用

1. 在學生畫面拍照並送出進度。
2. 切到教授畫面，按通過或退回。
3. 打開時間軸查看紀錄。想重來就按重設範例資料。

## 使用技術

React、TypeScript、Vite、Tailwind CSS

## 檔案說明

`src/components/StudentCaptureView.tsx`（學生）、`ProfessorReviewView.tsx`（教授）、`TimelineArchiveView.tsx`（時間軸）

## 已知限制

- LINE 通知是畫面上的模擬，不會真的傳送。
- 資料存在瀏覽器，學生和教授在不同裝置上看不到彼此的更新。
