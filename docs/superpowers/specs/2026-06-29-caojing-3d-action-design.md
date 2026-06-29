# 草精抢新娘 3D — 游戏设计文档 (Design Spec · SP-A)

- **日期**: 2026-06-29
- **状态**: 设计已与需求方确认，待写实现计划 (writing-plans)
- **来源参考**: `/home/applo/project/qiangxinliang`（草精抢新娘 Godot 版的设计文档 + `match_sim` 玩法逻辑内核）；玩法原型为网易《天下手游·草精抢新娘》
- **一句话定位**: 把"草精抢新娘"的**抢新娘 ↔ 护送新娘**攻防博弈，做成基于 **Babylon.js** 的**第三人称 3D 动作 web 游戏**；本期 **SP-A 为单机 vs bot**。

---

## 1. 项目定位与关键决策

- **平台**: Web（浏览器）
- **引擎**: **Babylon.js**（纯 web 引擎；Havok 物理可用，但 SP-A 关键路径不依赖它）
- **路线**: 自由 3D 重做（非网格忠实移植）——第三人称动作
- **核心爽点**: 抢新娘 ↔ 护送新娘的攻防博弈（追逃、拦截、接应）
- **分期**:
  - **SP-A**：单机核心玩法 vs bot（本 spec 范围）
  - **SP-B**：web 联网 3v3（最硬的部分，单独做）
  - **SP-C**：内容深度与打磨（更多门派/地图/技能、音效、平衡）

### 1.1 决策记录（本 brainstorm 已定）

| 决策点 | 结论 |
|---|---|
| 引擎 | **Babylon.js**（弃用 messenger-copy 的 Three.js 栈；messenger-copy 出局） |
| 复用来源 | qiangxinliang 的**设计文档 / 玩法逻辑 / sim-view 分层哲学 / 数据驱动模型 / bot AI 设计**作为**蓝图**，用 TS 在 Babylon 上重新实现 |
| 机制保真度 | **自由 3D 重做**（非忠实网格移植）|
| 动作包 | 跑 + 闪避/冲刺 + 平A + 1 个近战技能 + 放泡泡 |
| 竞技场 | 为玩法新建（双方新娘区 + 复活区 + 掩体/隘口） |
| 队伍规模 | **3v3**（玩家 + 2 友 bot vs 3 敌 bot）|

---

## 2. 架构（sim 与渲染分层）

继承 qiangxinliang 的关键哲学（sim/view 分离），改成 Babylon 实现。**三层：**

```
┌─ 输入层    键鼠 → 组装成意图（移动方向/闪避/平A/技能/放泡泡）──────────┐
├─ Sim 层（权威 · 纯 TS · 固定步长 · 可纯单测 · 无 Babylon 依赖）─────────┤
│   MatchSim 拥有所有"影响游戏结果的状态"：                            │
│   · 实体位置（固定 tick 用速度积分，确定性）                         │
│   · HP、存活/摔倒状态、技能 CD、泡泡引信与爆炸、连锁                 │
│   · 新娘状态（可抢/被搬/掉落/得分）、得分、胜负                      │
│   · AoE/近战命中判定（简单 TS 几何：球体/AABB/距离）                 │
│   从 qiangxinliang 的 match_sim/player/bride/bubble/explosion 移植逻辑 │
├─ 表现层（Babylon.js · 只读 sim 状态）──────────────────────────────────┤
│   · 从 sim 读位置/状态 → 驱动 mesh、第三人称相机、动画、粒子、音效     │
│   · GUI/HUD（血量/技能 CD/双方新娘数/小地图）                        │
└───────────────────────────────────────────────────────────────────────┘
```

### 2.1 关键规则（均为 SP-B 联网留路）

1. **Sim 是唯一权威**：所有影响胜负的状态（含位置）归 sim，固定步长、确定性友好。Babylon 只读不写游戏状态。
2. **摔倒是状态机，不是物理布娃娃**：被炸 → 进入 `down` 状态（失控 N 秒）→ 恢复。Havok 不决定"谁赢"。
3. **SP-A 碰撞/AoE/近战命中用简单 TS 几何**（球体/AABB/距离），在 sim 内完成，**不依赖 Havok**。Havok 留到需要布娃娃/复杂物理时作为表现层增强再加入，不进关键路径。理由：SP-A 竞技场就是几个墙体/掩体盒子，简单几何够用；这样 sim 保持纯 TS、可纯单测、SP-B 可直接复用。

---

## 3. 组件清单（各自单一职责、可独立测试）

**Sim 层（纯 TS，零 Babylon 依赖，可纯单测）**

| 组件 | 职责 | 依赖 |
|---|---|---|
| `MatchSim` | 权威编排：固定 tick，推进移动/技能/泡泡/新娘/复活/得分/胜负 | 所有实体模型 + 机制模块 |
| `Fighter`（模型） | 位置/速度、HP、阵营、状态(alive/down/respawn)、技能 CD、搬运中的新娘 | — |
| `Bubble`（模型） | 位置、owner、引信计时、AoE 半径、是否已爆 | — |
| `Bride`（模型） | 位置、状态(可抢/被搬/掉落/得分)、搬运者、归属阵营 | — |
| `ArenaModel` | 纯数据：墙体/掩体 AABB、双方新娘区、复活区、边界 | — |
| `explosion.ts` | AoE 解析：距离判定命中 → 伤害+摔倒 + 连锁引爆 | Fighter/Bubble |
| `combat.ts` | 近战：平A（弧形/距离）、技能效果解析 | Fighter |
| `movement.ts` | 角色控制器：速度积分 + 墙体 AABB 碰撞解析 | Fighter/ArenaModel |
| `brideLogic.ts` | 抢取/搬运/掉落/回点得分 状态机 | Fighter/Bride/ArenaModel |
| `botBrain.ts` | 给 bot 产出意图（抢/打/放泡/护送），纯逻辑 | SimState |
| `matchConfig.ts` + `abilityDefs.ts` | 可调数据：tick 率/HP/速度/引信/AoE/摔倒时长/CD/新娘刷新/搬运减速/胜场 N | — |

**桥接层**

| 组件 | 职责 | 依赖 |
|---|---|---|
| `intent.ts` | 共享类型：意图（移动向量/闪避/平A/技能/放泡） | — |
| `inputBinder.ts` | 键鼠 → 玩家意图 | intent |

**表现层（Babylon.js，只读 sim）**

| 组件 | 职责 | 依赖 |
|---|---|---|
| `GameRenderer` | Babylon 引擎/场景/相机(第三人称跟随)/灯光；每帧读 SimState → mesh/动画/粒子/音效；按 ArenaModel 搭竞技场视觉 | Babylon + SimState |
| `hud.ts` | Babylon GUI：血量/技能 CD/双方新娘数/小地图 | Babylon GUI + SimState |

**装配（SvelteKit 页面）**：建 canvas → 实例化 `MatchSim` + `GameRenderer` + `InputBinder` + 每个 bot 一个 `BotBrain` → 跑"固定 tick sim + 每帧渲染"双循环。

### 3.1 关键接口（贯穿全栈的契约）

```
MatchSim.tick(dt, intents: Intent[]) → SimState   // intents 含玩家 + 所有 bot
GameRenderer.render(SimState)                       // 只读，绝不写游戏状态
```

这条契约是 sim/表现解耦的核心，也是 SP-B 联网时"主机 tick、客户端渲染"的抓手。

---

## 4. 数据流与对局生命周期

### 4.1 单帧（rAF 渲染循环，固定步长 sim）

```
每帧 rAF:
  realDt = now - lastFrame
  accumulator += realDt
  while accumulator >= FIXED_DT (1/60):          ← sim 确定性步进
      playerIntent = inputBinder.sample()         ← tick 时采样键鼠
      botIntents   = botBrains.map(b => b.decide(lastSimState))
      lastSimState = MatchSim.tick(FIXED_DT, [playerIntent, ...botIntents])
      accumulator -= FIXED_DT
  GameRenderer.render(lastSimState)               ← 只读最新快照渲染
  hud.update(lastSimState)
```

- sim 用**固定 dt** 步进（确定性）；渲染按显示器频率。
- SP-A 单机直接渲染最新快照，**无需插值**（插值是 SP-B 的事）。
- 输入在 **tick 时采样**；bot 用上一帧 SimState 决策。
- 后台标签致 accumulator 爆涨 → 每帧步数设上限，防"死亡螺旋"。

### 4.2 对局生命周期

```
启动 → 加载 MatchConfig/ArenaModel/abilityDefs
     → 建竞技场视觉(GameRenderer)、生成 6 个 Fighter(玩家+2友bot / 3敌bot)于各自复活区
     → 在双方新娘区按计时刷新新娘
     → 进入 Play(tick 循环)
Play:  抢新娘 → 搬运(减速) → 回本方区得分+1 / 被打断(摔倒/死亡)→新娘掉落可重抢
       Fighter 被泡泡炸 → 摔倒(down 态 ~1.2s 失控,搬着新娘则掉落); HP 归零 → 死亡 → 复活区倒计时 ~5s 重生
End:   某方新娘数达 N(SP-A 默认 3) 或计时到 → 结算 → 可重开(回到启动)
```

### 4.3 新娘机制（核心爽点）

每方新娘区定时刷新新娘 → 走到**敌方**新娘旁抢取（附着搬运、移速降低）→ 护送回**本方**新娘区得分 +1 → 搬运者被摔倒/死亡则新娘**掉落原地、可被任何人重抢**。这圈"抢 ↔ 护 ↔ 截"的博弈就是玩法核心。

---

## 5. 默认数值 / 测试 / 边界

### 5.1 默认数值（全部可调，写进 `matchConfig`/`abilityDefs`；平衡靠改数据不碰代码）

| 项 | 默认值 | 项 | 默认值 |
|---|---|---|---|
| Sim 步长 | 1/60 (60Hz) | 泡泡引信 | 2.5s |
| Fighter HP | 100 | 泡泡 AoE 半径 | 3m（地面圆）|
| 移速 | 6 m/s | 泡泡伤害 / 摔倒时长 | 25 / 1.2s |
| 闪避 | 12 m/s 冲刺 0.25s, CD 3s | 泡泡同时上限 / CD | 1 个 / 3s（可连锁）|
| 平A | 距离 2.5m, 扇形 90°, 伤 12, CD 0.5s | 死亡复活 | HP 0 → 复活区 5s |
| 近战技能 | 距离 3.5m, 伤 30, 击退, CD 8s | 新娘刷新 | 每方 15s/个 |
| 新娘搬运减速 | 40% | 抢取/得分半径 | 2m |
| 胜场 N | 3（SP-A；原版 5）| 对局计时 | 5 min（超时新娘多者胜）|
| 竞技场 | ~40×40m，两端新娘区+复活区，中部数个掩体盒形成隘口 | | |

### 5.2 测试策略（复刻 qiangxinliang 的 GUT 思路，落到 Vitest）

sim 是纯 TS，直接单测：

- `explosion`：AoE 命中、连锁引爆
- `brideLogic`：抢/搬/掉落/得分状态机、摔倒掉新娘
- `combat`：近战命中（弧形/距离）、技能效果
- `movement`：墙体碰撞解析
- `MatchScore`：胜负判定
- `botBrain`：产出合法意图、朝目标行动的健全性
- 集成：headless 跑 `MatchSim` N tick + 脚本输入，断言终态（无 Babylon）
- 表现层：不单测，靠实玩验证 + 一个"渲染不抛错"的冒烟测试

### 5.3 边界 / 错误处理

- 越界 → 钳回竞技场；bot 卡住 → botBrain 兜底（朝目标）+ 小随机
- 泡泡 CD 中放置 → 静默忽略；sim tick 抛错 → 捕获、记日志、不崩渲染循环
- 资产缺失（SP-A 用基本几何体）→ 回退到 primitive mesh

---

## 6. 与参考项目的关系

- **qiangxinliang（Godot）**：作为**蓝图**。其设计文档、玩法逻辑（`match_sim`/player/bride/bubble/explosion）、sim/view 分层哲学、数据驱动的门派/技能模型、bot AI 设计全部带过来，用 TS 在 Babylon 重新实现。**GDScript 代码本身不直接移植**，移植的是逻辑与设计。
- **messenger-copy（Three.js）**：**出局**。它是 3D 场景查看器，与本动作玩法无关；其渲染脚手架也不再使用（已改用 Babylon）。

---

## 7. SP-A 范围之外（留给 SP-B / SP-C）

- **SP-B 联网**：WebRTC 或 WebSocket + 权威服务器/主机授权；复制/插值/预测回滚；大厅/匹配。架构上 sim 已为"主机 tick、客户端发输入"留好抓手。
- **SP-C 内容**：更多门派/技能/地图、完整胜负规则（超时三级裁定）、音效/美术、平衡调参。
- **物理增强**：需要布娃娃/复杂物理时，引入 Havok 作为表现层增强（不改变 sim 权威）。

---

## 8. 待解 / 后续

- 数值平衡（引信/爆炸/护送/复活/对局时长）需在 SP-A 反复迭代调参。
- bot AI 行为树/效用函数的具体设计（抢/护/截的优先级）在实现计划阶段细化。
- 第三人称相机手感（灵敏度、碰撞防穿墙）在实现阶段打磨。
- 美术/音效方向本 spec 未覆盖，后续单独定（SP-A 用基本几何体占位）。
