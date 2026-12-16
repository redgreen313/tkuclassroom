# 淡江課程快速查詢

透過網址參數查詢淡江大學課程（教室）資訊的靜態頁面，不儲存任何資料。

## 使用方式

開啟帶參數的網址即自動查詢：

```
https://<帳號>.github.io/<repo>/classroom.html?R1=7&classno=B513
```

- `R1`：查詢類型，預設 `7`，可省略
- `classno`：課號，例如 `B513`

也可以用根目錄網址：`https://<帳號>.github.io/<repo>/?R1=7&classno=B513`

不帶參數開啟時，頁面會顯示輸入表單，並產生帶參數的分享網址供複製。

## 原理

頁面讀取網址上的 `R1` 與 `classno`，以 POST（`func=go`）送到淡江課程查詢系統
`https://esquery.tku.edu.tw/acad/query_result.asp`。
