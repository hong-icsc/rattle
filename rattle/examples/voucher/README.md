# 傳票借貸平衡檢核（契約草稿）

這是 Agentic ERP 概念驗證用的 Rattle crate 草稿：傳票過帳前的檢核函式 `validate`，加上它的形式化契約。目標是「AI Agent 寫或改這段程式，只要證明不過，就不能上線」。

> 狀態：**草稿，尚未經 Rattle 編譯器驗證**。規格定義與小計引理已用 AnTT 單獨檢查（見下方「已檢查與未檢查」）。

## 要讀哪裡

只要讀兩個地方，就知道這段程式保證了什麼：

1. `src/lib.rt` 裡 `validate` 的 `ensures` 契約
2. `specs/Lib.antt`，契約用到的業務規則定義

`proofs/` 是證明，由 AnTT 檢查，不需要人工審閱。

## 業務規則

| 規則 | 規格名稱 |
|---|---|
| 一筆分錄只能記借方或貸方其中一邊，且金額不為零 | `line_ok` |
| 傳票至少兩筆分錄 | `Valid` 的第一項 |
| 每筆分錄都格式正確 | `all_ok` |
| 借方總額等於貸方總額 | `Balanced` |
| 金額以「分」為單位的整數表示，總額放得進 u64 | `Fits` |

## 契約保證什麼

| 契約 | 白話 |
|---|---|
| `sound` | 回傳 `Ok` 就代表傳票合法。不平衡的傳票絕不會放行 |
| `complete` | 合法、而且總額沒有溢位的傳票一定放行，不會誤擋 |
| `too_few` | 回報「分錄太少」時，分錄確實少於兩筆 |
| `bad_line` | 回報「第 i 筆有錯」時，第 i 筆確實格式錯誤，而且是第一筆錯誤的分錄 |
| `overflow` | 回報溢位時，總額確實放不進 u64 |
| `unbalanced` | 回報不平衡時，附上的兩個數字就是真正的借方、貸方總額，而且兩者不相等 |

`#![total]` 另外保證這個函式不會 panic、一定會結束；Rattle 本身則保證沒有未定義行為，例如陣列越界或整數溢位。

## 已檢查與未檢查

- **已檢查**：`check/` 是一份獨立的 AnTT 專案，用本地的 `Line` record 代替編譯器產生的型別，其餘內容與 `specs/Lib.antt`、`proofs/Totals.antt` 相同，另外附一個合法傳票的範例和兩個反例（借貸不平衡、同一筆分錄借貸兩邊都有金額）。17 條宣告都用 `antt check --no-cache` 檢查通過：

  ```sh
  (cd ../../../antt && cargo build --release -p antt)   # 約 15 分鐘
  cd check && ../../../../antt/target/release/antt check --no-cache src
  ```

- **未檢查**：`src/lib.rt` 的契約與迴圈不變量是否能讓預設戰術證完。這需要先建出 Rattle 編譯器（約 4 到 6 小時、32 GiB 記憶體），再到 `rattle/` 執行：

  ```sh
  bazel run //examples/voucher:voucher.dev   # 列出還沒證完的目標
  bazel build //examples/voucher             # 結束代碼 0 才算全部證完
  ```

  預期會剩下幾個目標需要手寫證明，最可能的是 `bad_line`（要用 `take_next` 把「前 i 筆都正確」接到第 i 筆）與 `overflow`（要用 `total_debit-prefix` 說明中途溢位代表總額也溢位）。

## 下一步可以加的規則

- 過帳：把一張合法傳票記入各科目餘額後，試算表仍然借貸平衡
- 科目必須存在於會計科目表中，且是可記帳的明細科目
- 同一張傳票的分錄屬於同一個會計期間
