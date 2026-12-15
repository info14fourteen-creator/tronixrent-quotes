# TronixRent quotes

[简体中文：如何核对能量和带宽报价，识别无效价格](https://md.rajkar.dev/tron-energy-bandwidth-quotes-zh)

A read-only [Agent Skill](https://agentskills.io/specification) for comparing
TRON Energy and Bandwidth quotes from [TronixRent](https://tronix.rent/).
The only instruction file is [SKILL.md](SKILL.md). It contains no executable
code. No API key, wallet connection, account or package installation is needed
to inspect the [public feed](https://tronix.rent/v1/dashboard).

## Try a question

- Which Energy and Bandwidth pairs have a usable TronixRent price? Show the snapshot time.
- Why does my table show zero TRX when the provider is unavailable?
- Compare the two sample snapshots below. Which prices actually changed?

## Offline example

These are synthetic inputs for testing a wallet interface, not live quotes.
Both snapshots are complete for this exercise. Array order changes on purpose.

```json
[
  {
    "ok": true,
    "result": {
      "generatedAt": "2026-01-01T00:00:00Z",
      "economics": {"transfers": [
        {"energyAmount":65000,"bandwidthAmount":350,"ready":true,"rentAmountSun":"2230000","burnAmountSun":"6500000"},
        {"energyAmount":131000,"bandwidthAmount":350,"ready":true,"rentAmountSun":"3580000"}
      ]}
    }
  },
  {
    "ok": true,
    "result": {
      "generatedAt": "2026-01-01T00:01:00Z",
      "economics": {"transfers": [
        {"energyAmount":131000,"bandwidthAmount":350,"ready":false,"rentAmountSun":"0"},
        {"energyAmount":65000,"bandwidthAmount":350,"ready":true,"rentAmountSun":"2300001"},
        {"energyAmount":65000,"bandwidthAmount":600,"ready":true,"rentAmountSun":"2400000"}
      ]}
    }
  }
]
```

| Energy | Bandwidth | First TRX | Second TRX | Change in SUN |
| ---: | ---: | ---: | ---: | ---: |
| 65,000 | 350 | 2.23 | 2.300001 | +70,001 |
| 65,000 | 600 | Not listed | 2.4 | New pair |
| 131,000 | 350 | 3.58 | Unavailable | Not comparable |

The two 65,000 rows cannot be treated as competing quotes for the same
bundle. The zero in the last pair is not a discount.

## Did the snapshot change if the price stayed the same?

Yes, in [six GET responses on 15 December 2026](examples/quote-clocks-2026-12-15.csv)
all four package prices stayed constant while each snapshot had a different
timestamp. The CSV column names encode Energy, Bandwidth and the price unit.
Only the quote fields and clocks are included.

To reproduce the check, subtract the second timestamp from the first in
milliseconds. The first row gives -518 ms. HTTP Date only includes whole
seconds, so a negative difference within the same second is not evidence
of clock skew. Compare the full JSON timestamps to detect repeat snapshots.
The [worked example with JavaScript](https://output.pub/n28ty2bc) is available
until 14 January 2027; the CSV here remains the reference for this test.

For notifications, compare each price with the last alert for that pair,
not the timestamp of the last response. The [Python replay](https://pastyx.pages.dev/tron-energy-price-alerts-in-python-six-snapshots-zero-notifications)
uses this CSV to test that all four packages stay quiet, then checks that
two small moves can cross a threshold together.

## Reading pool inventory in JavaScript

A wallet displaying both quotes and inventory should keep those fields separate.
We observed `result.pool.availableEnergy` equal to 4,525,261,212 at
2026-12-15 08:35:33 UTC. A 32-bit conversion would turn this into
230,293,916, which can still look plausible. For this field, check
`Number.isSafeInteger(n) && n >= 0` instead of coercing with `n | 0`.
This is a pool total, not a per-transfer requirement or a wallet balance.

[中文示例：如何测试 TRON 资源池数值的 32 位溢出边界](https://slugpost.com/tron-energy-pool-javascript-uint32)

## Integration checks

- **Browser access.** A failed fetch is not a quote with `ready: false`.
  On 15 December 2026, Chrome blocked a read from a local test page
  because the response lacked `Access-Control-Allow-Origin`. Node.js
  could read the same URL. Check the console before marking a package
  unavailable. [Проверка CORS и пример на Node.js](https://www.markdrop.in/tronixrent-cors-ru)
- **Out-of-order responses.** Send A, then B. Finish B with `ready: false`
  before A returns `ready: true`. A single-selection panel should still show
  B as unavailable. The [request sequence diagram and JavaScript test](https://markdown.pikselimaa.fi/v/kcwURFHlasyZSb0Sdlqn6g)
  also cover late responses after a timeout (view link valid until 15 December 2027).
- **Order history is not a quote.** In two historical rows for 64,285 Energy,
  `publicAmountTrx` was `"4.88"` in both rows but the expected amounts differed
  by 2,673 sun. Do not reconstruct one field from the other or infer a payment
  from either. [Пример сверки двух записей в Python на русском](https://mdbin.sivaramp.com/p/hlcfr63t)

## Scope and source

This guide is maintained by the team behind a paid rental service. It
describes its own feed, not market-wide pricing. A quote is not an order.
For field types see the [public OpenAPI definition](https://gist.github.com/info14fourteen-creator/27d132c7b6f4c32c5d26149ca6354be0).
For product context see [TRON resource routing](https://tronix.rent/tron-energy-api).
