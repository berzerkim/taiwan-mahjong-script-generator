# 爆胡区剧本生成核心逻辑规格

版本：V1.1
日期：2026-12-21
适用对象：游戏客户端、游戏服务端、数值系统、测试工程师

## 1. 文档目的

本文只定义游戏内“剧本生成引擎”的代码逻辑，不包含网页、表单、本地存储、导入导出或展示层实现。

游戏程序向引擎传入：

- 剧本局数与胜局约束。
- 玩家初始货币。
- 房间和动线。
- 台数、倍率和服务费。
- 连胜、连败和连平限制。
- 水位目标和系统局概率。
- 需要生成的剧本数量。

引擎返回：

- 指定数量的合法剧本。
- 每局结果、房间、台数、胡法、结算和水位。
- 每套剧本的最终水位及目标偏差。
- 无解时的具体冲突原因。

## 2. 引擎边界

引擎负责：

1. 选择实际剧本长度。
2. 生成玩家房间路线。
3. 生成每局的胜、负、平结果。
4. 生成胜负局台数和胡法。
5. 计算服务费和玩家余额。
6. 计算 RTP 或固定净输赢水位。
7. 触发系统局并进行概率衰减。
8. 在剧本末段向目标水位收敛。
9. 验证所有硬约束。
10. 从候选池选出最优的指定数量剧本。

引擎不负责：

- 真实牌墙和手牌生成。
- 玩家出牌步骤。
- 其他三名玩家的完整行为。
- 匹配、账号、支付或风控。
- 剧本何时在真实游戏中启用。

## 3. 总体生成流程

```mermaid
flowchart TD
    A[输入 GenerateConfig] --> B[配置校验]
    B --> C{是否合法}
    C -- 否 --> D[返回具体错误]
    C -- 是 --> E[建立候选池]
    E --> F[随机选择实际剧本长度]
    F --> G[计算最低胜局数和可行性]
    G --> H[生成房间路线]
    H --> I[逐局枚举合法结果]
    I --> J{进入末段收敛?}
    J -- 否 --> K[普通局或系统局选择]
    J -- 是 --> L[选择最接近目标的胜负候选]
    K --> M[结算并更新状态]
    L --> M
    M --> N{剧本结束?}
    N -- 否 --> I
    N -- 是 --> O[独立验算与去重]
    O --> P[按终局偏差排序]
    P --> Q[返回指定数量剧本]
```

## 4. 核心接口

建议提供纯函数接口：

```ts
type GenerateResult =
  | {
      ok: true;
      scripts: GeneratedScript[];
      diagnostics: GenerationDiagnostics;
    }
  | {
      ok: false;
      errors: GenerationError[];
      diagnostics: GenerationDiagnostics;
    };

function generateScripts(config: GenerateConfig): GenerateResult;
```

要求：

- 函数不依赖全局状态。
- 相同配置、相同算法版本、相同随机种子必须得到相同结果。
- 所有随机选择必须使用传入种子创建的伪随机数生成器。
- 生成结束后必须调用独立验算器复算结果。

## 5. 输入数据结构

## 5.1 总配置

```ts
interface GenerateConfig {
  algorithmVersion: string;
  seed: number;

  initialCurrency: number;

  rounds: RoundConstraint;
  wins: WinConstraint;
  streaks: StreakConstraint;
  tais: TaiConstraint;

  route: RouteConfig;
  rooms: RoomConfig[];

  water: WaterConfig;
  settlement: SettlementConfig;

  scriptCount: number;
}
```

## 5.2 剧本局数

```ts
interface RoundConstraint {
  min: number | null;
  max: number | null;
}
```

规则：

- `min` 和 `max` 允许范围为 1～100。
- `null` 表示不限制。
- 计算时，空下限按 1 处理，空上限按 100 处理。
- `max` 不得小于 `min`。

## 5.3 胜局约束

```ts
interface WinConstraint {
  minCount: number | null;
  maxCount: number | null;
  minRatePercent: number | null;
}
```

规则：

- `minCount`：最少胜局，空表示不限制。
- `maxCount`：最多胜局，空表示最多等于实际剧本长度。
- `minRatePercent`：最低胜局占比，允许 0～100，空表示不限制。

根据实际剧本长度计算有效最低胜局数：

```text
rateMinWins =
  minRatePercent 为空
    ? 0
    : ceil(actualRounds × minRatePercent ÷ 100)

effectiveMinWins = max(
  minCount 为空时取 0,
  rateMinWins
)

effectiveMaxWins =
  maxCount 为空
    ? actualRounds
    : min(maxCount, actualRounds)
```

示例：

```text
actualRounds = 50
minRatePercent = 80
rateMinWins = ceil(50 × 0.8) = 40

因此剧本至少包含 40 个胜局。
```

## 5.4 连局约束

```ts
interface StreakConstraint {
  maxWin: number | null;
  maxLoss: number | null;
  maxDraw: number | null;
}
```

规则：

- 非空值必须大于等于 1。
- `null` 表示不限制。
- 平局打断连胜和连败。
- 胜局或负局打断连平。
- 系统局和终局收敛局同样必须遵守连局约束。

## 5.5 台数约束

```ts
interface TaiConstraint {
  winMin: number | null;
  winMax: number | null;
  lossMin: number | null;
  lossMax: number | null;
}
```

规则：

- 所有胜负局台数至少为 1。
- 平局台数为 `null`。
- 最小台为空时按 1 处理。
- 最大台为空代表业务上不限制。
- 最大台不得小于最小台。

为了避免无限枚举，程序可设置动态搜索上限，但不能把技术上限解释为业务硬限制。

建议搜索策略：

1. 首轮搜索 `minTai～minTai+8`。
2. 找不到合法结果时扩大搜索窗口。
3. 最终不超过动态台数上限。

动态台数上限：

```text
largestBalance =
  初始货币、所有房间下限、所有有限房间上限中的最大值

roomTaiCap =
  ceil((largestBalance - room.baseScore) ÷ room.taiPrice) + 2

dynamicTaiCap = max(50, 所有 roomTaiCap)
```

## 5.6 房间

```ts
interface RoomConfig {
  id: string;
  name: string;
  minCurrency: number;
  maxCurrency: number; // -1 表示无上限
  baseScore: number;
  taiPrice: number;
  serviceFeePercent: number;
  rank: number;
}
```

校验：

- 房间至少有一个。
- `id` 唯一。
- `minCurrency >= 0`。
- `maxCurrency == -1` 或 `maxCurrency >= minCurrency`。
- `baseScore >= 0`。
- `taiPrice > 0`。
- `serviceFeePercent` 在 1～100 之间。
- `rank` 唯一，用于判断升场和降场。

## 5.7 动线

```ts
type RouteMode = "fixed" | "specified" | "random";

interface RouteConfig {
  mode: RouteMode;

  fixedRoomId?: string;

  specifiedSegments?: Array<{
    roomId: string;
    rounds: number;
  }>;
}
```

固定房间：

- 所有局使用 `fixedRoomId`。

指定动线：

- 按顺序展开 `specifiedSegments`。
- 指定总局数可以小于实际剧本长度。
- 不足部分随机补齐合法房间。
- 指定总局数不得大于实际剧本长度。

随机动线：

- 第一局在初始货币可准入的房间中随机选择。
- 后续局随机选择房间。
- 随机结果仍必须通过余额和准入校验。

## 5.8 水位

```ts
type WaterMode = "rtp" | "fixedNet";
type FeeWaterMode = "deductFee" | "ignoreFee";

interface WaterConfig {
  mode: WaterMode;

  rtpTargetPercent?: number;
  fixedNetTarget?: number;

  feeMode: FeeWaterMode;

  drawRatePercent: number;

  systemBaseRatePercent: number;
  systemDecayPoints: number;
  systemMinRatePercent: number;
}
```

校验：

- RTP 目标必须大于等于 0。
- 固定净输赢允许负数。
- 平局概率必须在 0～100 之间。
- 系统局初始概率必须在 0～100 之间。
- 每次衰减必须在 0～100 个百分点之间。
- 最低触发概率必须在 0～100 之间。
- 最低触发概率不得高于初始概率。

## 5.9 结算倍率

```ts
interface SettlementConfig {
  ronWinMultiplier: number;
  tsumoWinMultiplier: number;
  discardLossMultiplier: number;
  opponentTsumoLossMultiplier: number;
}
```

所有倍率必须大于 0。

## 6. 输出数据结构

## 6.1 剧本

```ts
interface GeneratedScript {
  id: number;
  actualRounds: number;

  requiredMinWins: number;
  allowedMaxWins: number;

  finalWaterValue: number | "Infinity";
  targetWaterValue: number;
  targetDistance: number;

  totals: ScriptTotals;
  rounds: GeneratedRound[];
}
```

## 6.2 累计值

```ts
interface ScriptTotals {
  actualWon: number;
  waterWon: number;
  actualLost: number;

  actualNet: number;
  waterNet: number;

  winCount: number;
  lossCount: number;
  drawCount: number;
}
```

区别：

```text
actualWon = 玩家实际收到的胜局金额之和
waterWon = 按水位服务费口径统计的胜局收入之和
actualLost = 玩家实际输掉金额之和

actualNet = actualWon - actualLost
waterNet = waterWon - actualLost
```

## 6.3 单局

```ts
type RoundResult = "win" | "loss" | "draw";
type RoundMethod =
  | "ronWin"
  | "tsumoWin"
  | "discardLoss"
  | "opponentTsumoLoss"
  | null;

interface GeneratedRound {
  index: number;

  roomId: string;
  openingCurrency: number;
  buyInCurrency: number;

  result: RoundResult;
  method: RoundMethod;
  tai: number | null;

  score: number;
  multiplier: number | null;

  grossAmount: number;
  serviceFee: number;
  actualDelta: number;
  endingCurrency: number;

  waterBefore: number | "Infinity";
  waterAfter: number | "Infinity";

  controlType: "normal" | "system" | "convergence";
  systemTriggerProbability: number | null;

  nextRoomId: string | null;
  nextOpeningCurrency: number | null;
  transitionType: "stay" | "upgrade" | "downgrade" | "end";
}
```

## 7. 房间与余额规则

## 7.1 第一局

```text
openingCurrency = initialCurrency
```

第一局必须满足：

```text
openingCurrency >= room.minCurrency
```

## 7.2 本局带入

```text
buyInCurrency =
  room.maxCurrency == -1
    ? openingCurrency
    : min(openingCurrency, room.maxCurrency)
```

玩家总余额和本局带入金额是两个概念：

- 输钱最多损失本局带入金额。
- 赢得金额加到玩家总余额。

## 7.3 留在同一房间

```text
nextOpeningCurrency = endingCurrency
```

如果还有下一局：

```text
nextOpeningCurrency >= currentRoom.minCurrency
```

## 7.4 升场

当：

```text
nextRoom.rank > currentRoom.rank
```

则：

```text
nextOpeningCurrency = nextRoom.maxCurrency
```

要求：

- `nextRoom.maxCurrency != -1`。
- `nextOpeningCurrency >= nextRoom.minCurrency`。

## 7.5 降场

当：

```text
nextRoom.rank < currentRoom.rank
```

则：

```text
nextOpeningCurrency =
  nextRoom.maxCurrency == -1
    ? endingCurrency
    : min(endingCurrency, nextRoom.maxCurrency)
```

要求：

```text
nextOpeningCurrency >= nextRoom.minCurrency
```

## 7.6 剧本最后一局

- 不再校验下一房间准入。
- 最终余额允许低于当前房间下限。
- 生成目标不是让玩家破产。

## 8. 单局结算

## 8.1 单局分

胜负局：

```text
score = room.baseScore + room.taiPrice × tai
```

平局：

```text
score = 0
tai = null
multiplier = null
```

## 8.2 胜局

点炮胡：

```text
grossAmount = score × ronWinMultiplier
```

玩家自摸：

```text
grossAmount = score × tsumoWinMultiplier
```

服务费：

```text
serviceFee =
  round(grossAmount × room.serviceFeePercent ÷ 100)
```

实际变化：

```text
actualDelta = grossAmount - serviceFee
```

## 8.3 负局

玩家点炮：

```text
grossAmount = score × discardLossMultiplier
```

对手自摸：

```text
grossAmount = score × opponentTsumoLossMultiplier
```

实际变化：

```text
actualDelta = -min(buyInCurrency, grossAmount)
```

## 8.4 平局

平局表示其他玩家之间发生点炮，与目标玩家无关：

```text
grossAmount = 0
serviceFee = 0
actualDelta = 0
tai = null
method = null
```

## 8.5 结算后余额

```text
endingCurrency = max(0, openingCurrency + actualDelta)
```

## 9. 水位计算

## 9.1 水位收入

扣除服务费：

```text
本局水位收入 = actualDelta
```

不扣除服务费：

```text
本局水位收入 = grossAmount
```

注意：

- 该配置只改变水位统计。
- 玩家真实余额始终按扣除服务费后的 `actualDelta` 变化。

## 9.2 RTP 水位

```text
currentRtp = waterWon ÷ actualLost
```

特殊情况：

```text
waterWon == 0 且 actualLost == 0
  => currentRtp = targetRtp

waterWon > 0 且 actualLost == 0
  => currentRtp = Infinity
```

方向：

```text
currentRtp > targetRtp => above
currentRtp < targetRtp => below
currentRtp == targetRtp => onTarget
```

## 9.3 固定净输赢水位

```text
currentWaterNet = waterWon - actualLost
```

方向：

```text
currentWaterNet > fixedTarget => above
currentWaterNet < fixedTarget => below
currentWaterNet == fixedTarget => onTarget
```

## 10. 普通局

普通局结果概率：

```text
drawProbability = drawRatePercent ÷ 100

winProbability = (1 - drawProbability) ÷ 2
lossProbability = (1 - drawProbability) ÷ 2
```

例如：

```text
drawRatePercent = 10

draw = 10%
win = 45%
loss = 45%
```

随机前先过滤不合法结果，再在剩余结果中按权重重新归一化。

如果某结果权重为 0，但它是满足硬约束的唯一结果，引擎可以强制选择该结果，避免生成无解。

## 11. 系统局

## 11.1 系统局方向

```text
waterSide == above => systemResult = loss
waterSide == below => systemResult = win
waterSide == onTarget => 不触发系统局
```

## 11.2 偏离强度

### RTP

```text
rtpDeviation =
  (currentRtp - targetRtp)
  ÷ max(0.01, targetRtp)

intensity = clamp(abs(rtpDeviation), 0, 1)
```

`Infinity` 的偏离强度按 1 处理。

### 固定净输赢

```text
scale = max(
  1,
  abs(fixedTarget),
  initialCurrency × 0.25,
  room.baseScore + room.taiPrice × 3
)

fixedDeviation =
  (currentWaterNet - fixedTarget)
  ÷ scale

intensity = clamp(abs(fixedDeviation), 0, 1)
```

## 11.3 概率衰减

```text
decayedBaseRate = max(
  systemMinRatePercent,
  systemBaseRatePercent
    - triggeredSystemRoundCount × systemDecayPoints
)
```

实际触发概率：

```text
waterSide == onTarget:
  triggerProbability = 0

waterSide != onTarget:
  triggerProbability = clamp(
    max(
      systemMinRatePercent,
      decayedBaseRate × intensity
    ),
    0,
    100
  ) ÷ 100
```

## 11.4 衰减计数

- 成功触发一个系统局后，`triggeredSystemRoundCount += 1`。
- 普通局不重置计数。
- 终局收敛局不增加计数。
- 玩家从目标一侧跨到另一侧，或正好到达目标时，计数重置为 0。

## 11.5 系统局降级

如果系统局方向违反任一硬约束：

- 最大连胜、连败或连平。
- 最少/最多胜局。
- 剩余胜局可行性。
- 房间余额或准入。
- 台数范围。

则本局不使用系统局方向，降级为普通局，从合法结果中选择。

## 12. 胜局和连局约束求解

## 12.1 最大可安排胜局

生成前应计算在最大连胜条件下，指定长度最多可放入多少胜局。

伪代码：

```ts
function maxFutureWins(
  rounds: number,
  currentWinStreak: number,
  maxWinStreak: number | null
): number {
  if (maxWinStreak == null) return rounds;

  let wins = 0;
  let run = currentWinStreak;

  for (let i = 0; i < rounds; i++) {
    if (run < maxWinStreak) {
      wins++;
      run++;
    } else {
      // 必须插入一个非胜局打断连胜
      run = 0;
    }
  }

  return wins;
}
```

示例：

```text
剧本长度 = 50
最大连胜 = 4

可排列为：
赢赢赢赢 非赢
赢赢赢赢 非赢
...

最多胜局 = 40
```

## 12.2 逐局前瞻

每次选择本局结果前，必须保证剩余局数仍能完成最低胜局数。

```text
winsAfter =
  currentWinCount
  + (candidateResult == win ? 1 : 0)

maxWinsInRemaining =
  maxFutureWins(
    remainingRounds,
    candidateWinStreakAfter,
    maxWinStreak
  )

如果：
winsAfter + maxWinsInRemaining < effectiveMinWins

则该候选结果非法。
```

## 12.3 连平

单独维护：

```text
currentDrawStreak =
  result == draw
    ? currentDrawStreak + 1
    : 0
```

当：

```text
currentDrawStreak >= maxDraw
```

下一局不得继续选择平局。

## 13. 终局收敛

## 13.1 收敛局数

```text
convergenceRounds = max(
  3,
  ceil(actualRounds × 0.2)
)

convergenceStartIndex =
  actualRounds - convergenceRounds
```

从 `convergenceStartIndex` 开始进入终局收敛。

## 13.2 候选选择

终局收敛每局执行：

1. 枚举所有合法结果。
2. 枚举合法胡法。
3. 枚举合法台数。
4. 优先移除平局候选。
5. 对每个候选模拟结算后的累计水位。
6. 计算候选的目标偏差。
7. 选择目标偏差最小的候选。
8. 偏差相同的候选随机选择。

只有所有胜负候选都非法时，才允许平局兜底。

## 13.3 目标偏差

RTP：

```text
rtpDistance =
  abs(finalRtp - targetRtp) × 100
```

单位为百分点。

固定净输赢：

```text
fixedDistance =
  abs(finalWaterNet - fixedNetTarget)
```

单位为货币。

## 13.4 不保证精确命中

以下因素会导致目标只能近似命中：

- 房间底分。
- 台价。
- 胜负倍率。
- 服务费及四舍五入。
- 台数范围。
- 胜局占比。
- 最大连胜、连败和连平。
- 房间准入。

无法精确命中不是生成失败。引擎应返回最接近方案，并提供最终偏差。

## 14. 候选池

## 14.1 候选数量

```text
candidateTarget = min(
  400,
  max(150, scriptCount × 20)
)
```

最大尝试次数：

```text
maxAttempts = max(
  2400,
  candidateTarget × 40
)
```

## 14.2 候选去重

去重键至少包含：

```text
每局房间
+ 每局结果
+ 每局胡法
+ 每局台数
```

伪代码：

```ts
const key = rounds
  .map(r => `${r.roomId}-${r.result}-${r.method}-${r.tai ?? "-"}`)
  .join("|");
```

## 14.3 最终排序

排序优先级：

1. 终局目标偏差升序。
2. 胜局台数重复惩罚升序。
3. 随机打散同分候选。

台数重复惩罚可以综合：

- 胜局中出现次数最多的台数占比。
- 相邻胜局使用相同台数的比例。

从排序结果取前 `scriptCount` 套。

如果最终候选少于 `scriptCount`：

- 整体返回失败。
- 不返回数量不足的半成品。
- 返回找到的候选数和主要冲突原因。

## 15. 完整生成伪代码

```ts
function generateScripts(config: GenerateConfig): GenerateResult {
  const errors = validateConfig(config);
  if (errors.length > 0) {
    return failure(errors);
  }

  const rng = createSeededRandom(config.seed);

  const minRounds = config.rounds.min ?? 1;
  const maxRounds = config.rounds.max ?? 100;

  const candidateTarget = Math.min(
    400,
    Math.max(150, config.scriptCount * 20)
  );

  const maxAttempts = Math.max(
    2400,
    candidateTarget * 40
  );

  const candidates: GeneratedScript[] = [];
  const usedKeys = new Set<string>();
  const reasons = new Set<string>();

  for (
    let attempt = 0;
    attempt < maxAttempts && candidates.length < candidateTarget;
    attempt++
  ) {
    const actualRounds = randomInt(rng, minRounds, maxRounds);

    const minWins = calculateEffectiveMinWins(
      config.wins,
      actualRounds
    );

    const maxWins =
      config.wins.maxCount ?? actualRounds;

    if (minWins > maxWins) {
      reasons.add(
        `${actualRounds}局至少需要${minWins}胜，` +
        `但最多胜局仅允许${maxWins}`
      );
      continue;
    }

    const maximumWinsByStreak = maxFutureWins(
      actualRounds,
      0,
      config.streaks.maxWin
    );

    if (minWins > maximumWinsByStreak) {
      reasons.add(
        `${actualRounds}局至少需要${minWins}胜，` +
        `但最大连胜限制下最多只能安排${maximumWinsByStreak}胜`
      );
      continue;
    }

    const route = createRoute(
      config,
      actualRounds,
      rng
    );

    if (!route.ok) {
      reasons.add(route.error);
      continue;
    }

    const script = generateOneScript(
      config,
      route.rooms,
      minWins,
      maxWins,
      rng
    );

    if (!script.ok) {
      reasons.add(script.error);
      continue;
    }

    const verification = verifyScript(
      config,
      script.value
    );

    if (!verification.ok) {
      reasons.add(verification.error);
      continue;
    }

    const key = buildScriptKey(script.value);
    if (usedKeys.has(key)) {
      continue;
    }

    usedKeys.add(key);
    candidates.push(script.value);
  }

  if (candidates.length < config.scriptCount) {
    return failure([
      {
        code: "NOT_ENOUGH_SCRIPTS",
        message:
          `只能找到${candidates.length}套，` +
          `未达到要求的${config.scriptCount}套`,
        details: Array.from(reasons).slice(0, 4)
      }
    ]);
  }

  candidates.sort(compareScripts);

  return {
    ok: true,
    scripts: candidates.slice(0, config.scriptCount),
    diagnostics: buildDiagnostics()
  };
}
```

## 16. 单个剧本伪代码

```ts
function generateOneScript(
  config: GenerateConfig,
  rooms: RoomConfig[],
  requiredMinWins: number,
  allowedMaxWins: number,
  rng: Random
): OneScriptResult {
  let balance = config.initialCurrency;

  let totals: ScriptTotals = {
    actualWon: 0,
    waterWon: 0,
    actualLost: 0,
    actualNet: 0,
    waterNet: 0,
    winCount: 0,
    lossCount: 0,
    drawCount: 0
  };

  let lastResult: RoundResult | null = null;
  let currentWinStreak = 0;
  let currentLossStreak = 0;
  let currentDrawStreak = 0;
  let triggeredSystemRoundCount = 0;

  const output: GeneratedRound[] = [];

  const convergenceRounds = Math.max(
    3,
    Math.ceil(rooms.length * 0.2)
  );

  const convergenceStart =
    rooms.length - convergenceRounds;

  for (let index = 0; index < rooms.length; index++) {
    const room = rooms[index];
    const nextRoom = rooms[index + 1] ?? null;

    if (balance < room.minCurrency) {
      return failure(
        `第${index + 1}局进入${room.name}余额不足`
      );
    }

    const state = {
      index,
      balance,
      room,
      nextRoom,
      totals,
      lastResult,
      currentWinStreak,
      currentLossStreak,
      currentDrawStreak,
      requiredMinWins,
      allowedMaxWins
    };

    const legalCandidates =
      enumerateLegalRoundCandidates(
        config,
        state,
        rng
      );

    if (legalCandidates.length === 0) {
      return failure(
        `第${index + 1}局没有合法结果`
      );
    }

    let selected: RoundCandidate;

    if (index >= convergenceStart) {
      selected = selectConvergenceCandidate(
        config,
        totals,
        legalCandidates,
        rng
      );
    } else {
      const waterState = calculateWaterState(
        config,
        totals,
        room
      );

      const triggerProbability =
        calculateSystemTriggerProbability(
          config,
          waterState,
          triggeredSystemRoundCount
        );

      const systemResult =
        waterState.side === "above"
          ? "loss"
          : waterState.side === "below"
            ? "win"
            : null;

      const canUseSystemResult =
        systemResult != null
        && legalCandidates.some(
          c => c.result === systemResult
        );

      const triggered =
        canUseSystemResult
        && rng.next() < triggerProbability;

      if (triggered) {
        selected = randomCandidate(
          legalCandidates.filter(
            c => c.result === systemResult
          ),
          rng
        );

        selected.controlType = "system";
      } else {
        selected = selectNormalCandidate(
          config,
          legalCandidates,
          rng
        );

        selected.controlType = "normal";
      }
    }

    const beforeWater = calculateWaterState(
      config,
      totals,
      room
    );

    totals = applyCandidateToTotals(
      config,
      totals,
      selected
    );

    const afterWater = calculateWaterState(
      config,
      totals,
      room
    );

    if (
      beforeWater.side !== "onTarget"
      && afterWater.side !== beforeWater.side
    ) {
      triggeredSystemRoundCount = 0;
    } else if (
      selected.controlType === "system"
    ) {
      triggeredSystemRoundCount++;
    }

    updateStreakState(selected.result);

    output.push(
      buildGeneratedRound(
        state,
        selected,
        beforeWater,
        afterWater
      )
    );

    balance = selected.nextOpeningCurrency;
  }

  if (totals.winCount < requiredMinWins) {
    return failure("最终胜局数不足");
  }

  if (totals.winCount > allowedMaxWins) {
    return failure("最终胜局数超过上限");
  }

  return success(
    buildGeneratedScript(
      config,
      totals,
      output
    )
  );
}
```

## 17. 独立验算器

生成器完成后，必须由独立的 `verifyScript` 从初始状态重新计算整套剧本。

验算器不得直接信任生成阶段保存的累计值。

必须检查：

1. 局数是否在范围内。
2. 房间路线是否符合模式。
3. 第一局余额是否能进入房间。
4. 每次升场和降场余额是否正确。
5. 每局台数是否大于等于 1。
6. 平局台数是否为 `null`。
7. 单局分是否正确。
8. 胜负倍率是否正确。
9. 服务费是否正确四舍五入。
10. 实际金额变化是否正确。
11. 结算后余额是否正确。
12. 水位收入是否使用正确服务费口径。
13. RTP 或固定净输赢是否正确。
14. 胜局数是否满足数量与占比。
15. 是否超过最多胜局。
16. 是否突破最大连胜。
17. 是否突破最大连败。
18. 是否突破最大连平。
19. 非最后一局是否能进入下一房间。
20. `controlType` 是否符合系统局和收敛规则。
21. 终局目标偏差是否计算正确。

建议接口：

```ts
interface VerifyResult {
  ok: boolean;
  errors: Array<{
    roundIndex?: number;
    code: string;
    message: string;
  }>;
}

function verifyScript(
  config: GenerateConfig,
  script: GeneratedScript
): VerifyResult;
```

## 18. 错误码

建议至少包含：

```ts
type GenerationErrorCode =
  | "INVALID_CONFIG"
  | "INVALID_ROUND_RANGE"
  | "INVALID_WIN_RANGE"
  | "INVALID_WIN_RATE"
  | "WIN_RATE_CONFLICTS_WITH_MAX_WINS"
  | "WIN_RATE_CONFLICTS_WITH_STREAK"
  | "INVALID_STREAK"
  | "INVALID_TAI_RANGE"
  | "INVALID_ROOM"
  | "INVALID_ROUTE"
  | "ROOM_ENTRY_FAILED"
  | "ROOM_UPGRADE_HAS_NO_MAX"
  | "NO_LEGAL_ROUND_RESULT"
  | "NOT_ENOUGH_SCRIPTS"
  | "SCRIPT_VERIFICATION_FAILED";
```

错误必须包含可读信息。

示例：

```text
50局按最低胜局占比需要至少40胜，
但最多胜局仅允许35。
```

```text
50局需要至少50胜，
但最大连胜4最多只能安排40胜。
```

```text
第12局进入中级馆至少需要25,000，
当前余额只有20,000。
```

## 19. 硬约束优先级

从高到低：

1. 输入配置合法。
2. 房间准入和余额合法。
3. 实际剧本局数。
4. 最低/最高胜局和最低胜局占比。
5. 最大连胜、连败和连平。
6. 台数至少为 1 及台数范围。
7. 结算、倍率和服务费正确。
8. 终局水位尽量接近目标。
9. 系统局触发概率。
10. 普通局随机性。
11. 多套剧本差异性。

任何低优先级规则都不能突破高优先级硬约束。

例如：

- 为了达到 RTP，不能突破最大连胜。
- 为了满足系统局方向，不能让余额无法进入下一房间。
- 为了达到固定净输赢，不能生成 0 台。
- 为了保持目标值，终局收敛不能堆积平局。

## 20. 必测用例

## 20.1 50 局、80% 胜局占比

输入：

```text
rounds.min = 50
rounds.max = 50
wins.minRatePercent = 80
```

预期：

- 每套剧本 50 局。
- 每套至少 40 胜。

## 20.2 胜率与最大连胜冲突

输入：

```text
实际局数 = 50
最低胜局占比 = 100%
最大连胜 = 4
```

预期：

- 返回失败。
- 明确提示最多只能安排 40 胜。

## 20.3 最大连平

输入：

```text
平局概率 = 100%
最大连平 = 1
```

预期：

- 任意剧本最大连续平局数不超过 1。
- 无法继续平局时选择合法胜负结果。

## 20.4 终局收敛不使用平局

输入：

```text
RTP 目标 = 100%
平局概率 = 10%
```

预期：

- 存在合法胜负候选时，所有收敛局均为胜局或负局。
- 不通过连续平局维持目标。

## 20.5 服务费水位口径

输入：

```text
毛收入 = 1000
服务费 = 50
```

预期：

- 扣费水位口径：`waterWon += 950`。
- 不扣费水位口径：`waterWon += 1000`。
- 两种模式玩家余额都只增加 950。

## 20.6 固定净输赢目标

输入：

```text
fixedNetTarget = -1000
```

预期：

- 精确可达时，目标偏差为 0。
- 最近只能达到 -900 时，正常返回并标记偏差 100。

## 20.7 指定动线不足

输入：

```text
实际剧本长度 = 6
指定动线 = 新手馆2局 + 初级馆2局
```

预期：

- 前 2 局为新手馆。
- 第 3～4 局为初级馆。
- 第 5～6 局随机补充合法房间。

## 20.8 连局限制

输入：

```text
最大连胜 = 4
最大连败 = 2
最大连平 = 1
```

预期：

- 所有剧本最大连胜不超过 4。
- 最大连败不超过 2。
- 最大连平不超过 1。
- 系统局和收敛局同样满足。

## 20.9 台数

预期：

- 所有胜负局台数大于等于 1。
- 不出现 0 台。
- 平局台数为 `null`。

## 20.10 生成数量

输入：

```text
scriptCount = 5
```

预期：

- 成功时返回 5 套不同剧本。
- 只能找到 3 套时整体失败，并返回具体原因。

## 21. 开发完成标准

满足以下条件视为核心生成引擎开发完成：

- `generateScripts` 不依赖界面或运行环境。
- 所有输入和输出均可序列化。
- 相同种子可以复现。
- 每套剧本通过独立验算器。
- 支持 RTP 与固定净输赢两种水位。
- 支持水位是否扣除服务费。
- 支持系统局概率衰减和跨水位重置。
- 支持固定、指定和随机动线。
- 支持最低胜局占比。
- 支持最大连胜、连败和连平。
- 支持终局收敛。
- 收敛阶段不堆积平局。
- 无法精确达到目标时返回最近结果和偏差。
- 无解时返回具体、可行动的错误。
