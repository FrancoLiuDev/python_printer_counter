# --scan_code 參數使用說明

## 功能說明

新增 `--scan_code` 參數，可以依據 Excel 中的 `scan_code` 欄位值來過濾要處理的印表機。

## 使用方式

### 基本用法（不過濾）
```bash
python GetPrinterCount.py --excel printers.xlsx --out output.csv
```

### 使用 scan_code 過濾
```bash
python GetPrinterCount.py --excel printers.xlsx --out output.csv --scan_code "A001"
```

只會處理 Excel 中 `scan_code` 欄位值為 "A001" 的印表機。

## Excel 格式範例

| ip | model | scan_code | username | password |
|---|---|---|---|---|
| 192.168.1.100 | M225dw | A001 | admin | pass123 |
| 192.168.1.101 | M426fdn | A001 | admin | pass456 |
| 192.168.1.102 | CP1525nw | B002 | admin | pass789 |
| 192.168.1.103 | M4103fdn | A001 | admin | pass000 |

### 執行範例

```bash
# 只處理 scan_code = "A001" 的印表機（會處理 3 台）
python GetPrinterCount.py --excel printers.xlsx --out output.csv --scan_code A001

# 只處理 scan_code = "B002" 的印表機（會處理 1 台）
python GetPrinterCount.py --excel printers.xlsx --out output.csv --scan_code B002
```

## scan_code 欄位名稱

程式會自動辨識以下欄位名稱（不區分大小寫）：
- `scan_code`
- `Scan_Code`
- `SCAN_CODE`
- `scancode`
- `ScanCode`

## 輸出結果

輸出的 CSV 檔案會包含 `scan_code` 欄位（如果 Excel 中有此欄位）：

| host | model | scan_code | parser_used | printer_total_impressions | status |
|---|---|---|---|---|---|
| 192.168.1.100 | M225dw | A001 | M225_M425_M426 | 12345 | ok |
| 192.168.1.101 | M426fdn | A001 | M225_M425_M426 | 23456 | ok |

## 執行畫面範例

```
[過濾] 依據 scan_code='A001' 過濾：4 台 -> 3 台
開始處理 3 台印表機...
[1/3] 正在連線 192.168.1.100 (M225dw)... ✓ 成功
[2/3] 正在連線 192.168.1.101 (M426fdn)... ✓ 成功
[3/3] 正在連線 192.168.1.103 (M4103fdn)... ✓ 成功

==================================================
處理完成！成功: 3 台，失敗: 0 台
結果已儲存至: output.csv
==================================================
```

## 注意事項

1. 如果 Excel 中沒有 `scan_code` 欄位，會顯示警告訊息，並處理所有印表機
2. 如果過濾後沒有符合的印表機，程式會顯示錯誤訊息並結束
3. scan_code 比對時會自動去除前後空白
4. scan_code 比對區分大小寫（"A001" 和 "a001" 視為不同）
