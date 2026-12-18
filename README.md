# lighter-points

[![lighter-points MCP server](https://glama.ai/mcp/servers/fjordfern941/lighter-points/badges/score.svg)](https://glama.ai/mcp/servers/fjordfern941/lighter-points)

Lighter 积分 / 排名查询 MCP 工具。把 `mcp_server.py` 接到 Claude Desktop / Claude Code / Cursor，直接在对话里查钱包在 Lighter 上的积分、排名、账户余额和空投资格。

数据来自 Lighter 公开接口，不需要私钥，不做链上写入。

## 安装

```bash
git clone https://github.com/fjordfern941/lighter-points
cd lighter-points
python -m pip install -r requirements.txt
cp config.example.json config.json   # 填你的钱包地址
```

## 配置（config.json）

```json
{
  "wallet": "0xYourWallet",
  "network": "lighter-mainnet",
  "index_url": "https://lp.78.17.213.106.sslip.io/p/index.bin"
}
```

`wallet` 填你要查的地址。只用公开数据，不保存私钥，不做链上写入。

## 接入 agent

- **Claude Desktop**：在 `claude_desktop_config.json` 的 `mcpServers` 里加

  ```json
  {
    "mcpServers": {
      "lighter-points": {
        "command": "python",
        "args": ["<path-to>/lighter-points/mcp_server.py"]
      }
    }
  }
  ```

- **Claude Code**：`claude mcp add lighter-points -- python <path-to>/mcp_server.py`
- **Cursor**：Settings → MCP → 新增，命令同上

## 工具

- `check_points(wallet?)` — 返回积分（周榜 / 累计）、排名、账户抵押余额、订单数、空投资格
- `check_ranking(limit?)` — 返回周榜 / 累计榜前 N 名

首次启动会在后台拉一次榜单快照缓存到 `.cache/`，之后的查询走本地缓存，响应更快。快照优先走 `index_url` 的镜像，失败时回落到官方接口。

## 隐私

本工具只读取 Lighter 公开接口，`config.json` 留在你本地。建议不要 commit 你的 `config.json`（已在 `.gitignore`）。

## License

MIT

## Try it online

Browse the server's tools and check its quality score on [Glama](https://glama.ai/mcp/servers/fjordfern941/lighter-points), or test it in [MCP Inspector](https://glama.ai/mcp/inspector).
