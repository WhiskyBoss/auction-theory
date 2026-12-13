# 拍賣理論實驗室 Auction Theory Lab

單一 HTML 檔、零外部依賴的拍賣理論互動實驗（繁體中文、手機優先）。

## 功能
- 四種格式親手玩：英式（升價）、荷式（降價時鐘）、第一價格密封、第二價格 Vickrey，對抗 1–9 位 AI
- 收益等價實驗：大量模擬比較四格式平均賣家收益 vs 理論值 (n−1)/(n+1)，含收益分佈圖
- 贏家詛咒示範：共同價值 + 噪聲訊號，天真出價 vs 壓價的平均利潤
- 策略速查與最佳出價計算 b = v·(n−1)/n

## 免責聲明
經濟學教育用途的模擬工具，價值與收益均為簡化模型模擬資料，不構成投資、投標或財務建議。

## 測試
`window.__app` 暴露 `vickreyAuction`、`firstPriceAuction`、`englishAuction`、`dutchAuction`、
`runExperiment`、`simulateWinnersCurse` 等核心邏輯，
jsdom 測試見 `~/workspace/tests-tmp/test-auction-theory.js`。
