## 开发自己的区块链

下面以本项目 `mychain` 为例，总结一次从零开始的完整流程。

### 1. 清空链状态

1. 停掉当前链：在运行 `ignite chain serve` 的终端按 `Ctrl + C`。
2. 在项目根目录执行（重新初始化并启动）：

```bash
cd /Users/nongzhang/Documents/web3-study/作业/mychain
ignite chain serve --reset-once
```

`--reset-once` 会清空之前的节点数据，从创世块重新启动。

### 2. 代币生产（发行）

本链默认有两个代币：
- `stake`：质押 / 系统默认的 staking 代币；
- `token`：在 `config.yml` 中配置的普通代币。

要调整“发行量”，修改根目录下 `config.yml` 中的账户配置，例如：

```yaml
accounts:
- name: alice
  coins:
  - 100000token
  - 200000000stake
- name: bob
  coins:
  - 50000token
  - 100000000stake
```

保存后再次执行：

```bash
ignite chain serve --reset-once
```

链重新初始化后，创世时就会按照新的配置“生产”这些代币。随后运行过程中，Cosmos SDK 的 `mint` 模块还会持续为验证人铸造 `stake` 作为区块奖励。

### 3. 新建用户（账户）

Ignite 使用本地 keyring（开发环境通常为 `test`）管理账户。

1. 查看已有账户：

```bash
mychaind keys list --keyring-backend test
```

2. 新建账户，例如 `user1`：

```bash
mychaind keys add user1 --keyring-backend test
```

会生成一个新的地址（形如 `cosmos1...`）和助记词。

### 4. 代币转账

1. 获取链 ID：

```bash
mychaind status 2>/dev/null | jq .NodeInfo.network
// 实际获取到的是null，不知道为啥，本项目实际运行时chain-id是mychain
```

2. 获取收款地址（例如 `user1`）：

```bash
mychaind keys show user1 --address --keyring-backend test
```

3. 从 `alice` 给 `user1` 转 100 个 `token`（将 `<user1-address>` 和 `<chain-id>` 替换为实际值）：

```bash
mychaind tx bank send \
  alice <user1-address> 100token \
  --from alice \
  --keyring-backend test \
  --chain-id <chain-id> \
  --fees 50stake \
  -y
```

4. 查询余额验证转账结果：

```bash
mychaind query bank balances <user1-address>
```

### 5. 矿工（验证人）

本链使用 Cosmos SDK 的 staking 模块，出块者为“验证人”（可以理解为矿工），配置在 `config.yml` 的 `validators` 字段中。

1. 查看当前验证人列表：

```bash
mychaind query staking validators
```

2. 从普通账户委托 `stake` 给某个验证人（模拟参与“挖矿”）。

首先获取某个验证人的 operator 地址，例如用 `jq` 取第一个：

```bash
mychaind query staking validators | jq '.validators[0].operator_address'
```

然后从 `user1` 委托 1000 个 `stake`（替换 `<val-operator-address>` 和 `<chain-id>`）：

```bash
mychaind tx staking delegate \
  <val-operator-address> 1000stake \
  --from user1 \
  --keyring-backend test \
  --chain-id <chain-id> \
  --fees 50stake \
  -y
```

### 6. 简易区块链浏览器

链运行时会在本地暴露 Tendermint RPC 接口，可以直接作为“简易区块浏览器”的数据源。

1. 在浏览器中打开当前状态：

- 访问 `http://localhost:26657/status`
- 在返回的 JSON 中的 `result.sync_info.latest_block_height` 可看到当前最新块高。

2. 查看某个具体高度的区块信息：

- 访问 `http://localhost:26657/block?height=5`
- 可以看到该高度区块的 header、交易等详细信息。

在此基础上，可以按需编写一个简单前端页面，通过 `fetch` 这些 RPC 接口来展示块高和区块信息，构成一个更友好的“区块链浏览器”界面。
