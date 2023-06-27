Welcome to the polis2023 wiki!


## FAQ
### 啟動 container 的方式有好幾種，要用哪一種？

以 production 環境為例：

- 如果沒有改東西，則使用 `make PROD start`
- 如果只有修改 .env，需使用 `make PROD start-recreate`
- 如果有修改程式（比如 CSS, JS），需使用 `make PROD start-rebuild`。
  - Updated: 如已上線，建議先 `make PROD build` 再 `make PROD start` 以免斷線太久

