# 紫府内测钥匙彩蛋

内测期间免费 500 次/月（按自然月重置），全网限量 10 把、先到先得。本批放出 2 把：

- 钥匙 A：`zifu_fYJXL64nLMSciTdGC0mN2C5TS_HRqt-o`
- 钥匙 B：`zifu_8fQouByO3ScQaozjTHW6kEkNdFOO1XD7`

接入方式（把钥匙填进 Bearer 那一格）：

```json
{
  "mcpServers": {
    "zifu": {
      "url": "https://www.huodouai.com/mcp/zifu",
      "headers": { "Authorization": "Bearer 你的钥匙" }
    }
  }
}
```

- 介绍页（含定价与数据说明）：https://www.huodouai.com/whitepaper/zifu-mcp-live-20261129.html
- 提醒：在线端点是演示实例，公开可读写、内容可能定期重置，请勿提交真实隐私与凭据。
- 自部署版数据全在本地，见本仓库 README。
