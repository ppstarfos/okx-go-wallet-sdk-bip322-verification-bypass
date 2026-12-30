# OKX go-wallet-sdk BIP322 签名验证绕过

> **状态：未向厂商提交；2026-12-30 按仓库所有者决定公开。**
> PoC 已于 2026-12-30 实跑确认。

## 漏洞一句话

`okx/go-wallet-sdk` 的 Bitcoin BIP322 验证
（`coins/bitcoin/message.go` 的 `VerifySimpleForBip0322`）：

- P2PKH（legacy `1...` 地址）分支无条件返回验证成功，垃圾签名
  `AAAA` 即可通过；
- SegWit / Taproot 分支不绑定公钥与地址，攻击者用自有密钥即可
  冒充受害者地址；
- 畸形签名打 SegWit/Taproot 会 panic 而非返回错误。

暂估 **High**（集成方据此放行资产时为 Critical 语境）：任何用该 SDK
做签名登录 / 所有权证明 / 提币确认的集成方都可能被冒充。

## 内容

- [FINDING.md](FINDING.md) — 漏洞详情、证据、影响与修复建议
- [poc/RESULTS.md](poc/RESULTS.md) — PoC 实跑环境与原始输出
- [poc/poc_bip322_test.go](poc/poc_bip322_test.go) — PoC 代码
  （放入克隆仓 `coins/bitcoin/` 后 `go test -run TestPoCBip322Verification -v`）
- [report/okx-submission-draft.md](report/okx-submission-draft.md) —
  提交 OKX 官方渠道的报告稿（英文，未提交）

## 实跑结论（2026-12-30）

```text
CASE1 p2pkh garbage-sig err=<nil>
CASE1b p2pkh garbage-sig attacker-pub err=<nil>
CASE2 segwit garbage-sig PANIC runtime error: index out of range [0] with length 0
CASE3 taproot garbage-sig PANIC runtime error: index out of range [0] with length 0
CASE4 segwit attacker-key victim-addr err=<nil>
CASE5 taproot attacker-key victim-addr err=<nil>
```

对象版本：`okx/go-wallet-sdk` HEAD
`89c5153f4669b0d81658b37bae902b62d495d574`。密钥与地址均为仓库
自带测试向量，未使用真实资金或真实私钥。
