# TRON 能量租赁报价查不到？先分清 curl 000、HTTP 500 和 ready=false

*作者：TronixRent 团队。本文由 AI 助手根据实际请求记录撰写并生成示例代码。我们提供付费资源租赁服务，本文以自家接口为例，不是第三方测评。*

钱包在发送 USDT TRC20 前查询 TRON 能量（Energy）和带宽（Bandwidth）价格。一次查询没拿到价格，界面应该显示什么？

先看一个真实的对照。2026 年 12 月 16 日，我们观察到同一个查询接口出现过两种情况（下文时间均为 UTC）：

- 17:01 前后，客户端收到了 HTTP 500。随后在 17:01:59 和 17:02:32，接口返回 HTTP 200，两次都有四组可用报价。
- 19:00 后的另一轮检查，curl 提示域名解析超时，输出的状态码为 000。同一台机器访问其他几个无关域名也遇到了解析超时。

第二次不能记作“服务端又返回了 500”。000 是 curl 没有拿到 HTTP 状态码时的输出，不是服务端发来的状态。即便这些现象同时发生，也不能据此断定是哪一方的 DNS 配置出了问题。19:12:13 UTC 复查时，该接口返回了 HTTP 200 和四组可用报价。以上是几个采样点，不代表故障持续时间或服务可用率。

## 先看请求，再看具体的资源组合

在终端执行一次只读查询。它不需要钱包地址或 API 密钥，也不会创建订单。

```sh
curl -sS --connect-timeout 5 --max-time 15 \
  -o /dev/null -w 'http=%{http_code} dns=%{time_namelookup} total=%{time_total}\n' \
  https://tronix.rent/v1/dashboard
printf 'curl_exit=%s\n' "$?"
```

这条命令只检查传输和 HTTP 状态，丢弃了响应正文。这里没有用 `--fail`，所以即使 HTTP 状态是 500，curl 的退出码也可能是 0。反过来，退出码 28 只说明超时，具体在哪一步，要结合错误信息判断。

| 观察结果 | 能下的结论 | 钱包界面建议 |
| --- | --- | --- |
| 000，且错误信息明确指出解析超时 | 本次未收到 HTTP 状态码 | 无法连接报价服务 |
| 500 | 收到错误响应，根因仍未知 | 暂时无法获取报价 |
| 200，但 JSON 无效，或 ok 不为 true | 本次结果不可用 | 报价数据不可用 |
| 200，目标组合的 ready 为 false | 这个组合暂无报价 | 仅禁用该选项 |
| 200，目标组合可用且价格字段有效 | 有该组合的报价 | 显示价格、资源数量和快照时间 |

## 一个容易漏掉的测试

假设用户需要 65,000 Energy 和 350 Bandwidth。下面两条是模拟数据，不是实时价格：

```js
const rows = [
  {energyAmount: 65000, bandwidthAmount: 0, ready: true, rentAmountTrx: "2.10"},
  {energyAmount: 65000, bandwidthAmount: 350, ready: false}
];

const selected = rows.find(r =>
  r.energyAmount === 65000 && r.bandwidthAmount === 350
);
const price = selected?.ready === true ? selected.rentAmountTrx : null;
console.assert(price === null);
```

如果只按 Energy 查找，就会把不含带宽的价格显示给用户。如果把空值替换成 0，又会让用户误以为租赁免费。实际接入时，请从 `result.economics.transfers` 读取组合，另行校验金额格式和快照时间。之前缓存的价格可以注明时间供参考，不应当作新报价继续操作。

## 给客服和开发者的排查记录

建议保留 UTC 时间、curl 退出码、HTTP 状态、快照时间、所选的 Energy 和 Bandwidth 数值，以及该组合的 ready 标志。请求尚未收到响应时，快照时间和 ready 都应留空。若用 false 填充空值，故障统计就会把网络超时误算成资源缺货。这项检查不需要记录钱包地址、密钥或签名。

[TronixRent 的 TRON 资源 API 说明](https://tronix.rent/zh/tron-energy-api)介绍了接入场景。读取报价免费，租赁资源需要付费。报价不是某个钱包最终实际支付的链上手续费。
