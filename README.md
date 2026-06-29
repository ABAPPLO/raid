# raid — 草精抢新娘 3D

基于 **Babylon.js** 的第三人称 3D 动作 web 游戏。核心玩法：**抢新娘 ↔ 护送新娘**的攻防博弈 + 地面 AoE 泡泡战斗 + 近战。

> 玩法原型为网易《天下手游·草精抢新娘》；设计蓝本来自本地 Godot 参考项目 `qiangxinliang`。

## 当前进度

设计阶段（SP-A：单机 vs bot）。完整设计见：

- [SP-A 设计文档](./docs/superpowers/specs/2026-06-29-caojing-3d-action-design.md)

## 分期

| 阶段 | 内容 | 状态 |
|---|---|---|
| **SP-A** | 单机核心玩法 vs bot（sim + Babylon 渲染 + bot AI）| 设计中 |
| **SP-B** | web 联网 3v3（WebRTC/WS + 权威服）| 待定 |
| **SP-C** | 内容深度与打磨（门派/地图/音效/平衡）| 待定 |

## 技术栈

- Babylon.js（web 引擎）
- TypeScript
- SvelteKit（外壳）
- Vitest（sim 纯逻辑单测）
