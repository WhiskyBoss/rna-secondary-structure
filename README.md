# RNA 二級結構折疊 RNA Secondary Structure

以 Nussinov / Zuker 風格動態規劃求 RNA 二級結構：O(n³) DP 遞迴
`DP[i][j] = min(DP[i+1][j], min_k E(i,k) + DP[i+1][k-1] + DP[k+1][j])`
求最小自由能（簡化配對能量模型）巢狀配對，再回溯重建最佳結構。

## 功能

- 範例序列（髮夾、tRNA 片段風格、雙髮夾、GC 富集、固定種子隨機）與自訂序列（T 自動轉 U，上限 120 nt）
- 可調最小環長度、GC / AU / GU 配對能量、GU 搖擺配對開關、堆疊加成開關
- 弧線圖（arc diagram，依配對類型著色）、DP 能量矩陣熱圖、dot-bracket 記號、配對清單
- 統計：估計 ΔG、配對數、長度、GC 含量
- 單一自包含 `index.html`，零外部相依，zh-Hant 介面，行動裝置優先響應式設計
- `window.__app` 暴露 `fold`、`canPair`、`pairEnergy` 等核心邏輯供測試

## 免責聲明

非營利教育用途之教學模型。能量參數為簡化示意值，並非 Turner 最近鄰參數或
ViennaRNA 等專業工具的預測；不含假結（pseudoknot），不應作為實驗或醫療決策依據。
