# 动画引擎深度对比

## GSAP vs anime.js vs Motion vs react-spring

| 维度 | GSAP | anime.js | Motion | react-spring |
|---|---|---|---|---|
| **⭐ Stars** | 24.6k | 67.9k | 31.8k | 29.1k |
| **大小** | ~60KB | 14KB | ~35KB | ~24KB |
| **框架** | 框架无关 | 框架无关 | React only | React only |
| **性能** | 20x CSS animations | 高效 | 高效（WAAPI底层） | 物理计算开销 |
| **时间线** | ✅ 核心特性 | ✅ Timeline | ✅ animate sequence | ✅ useTrail |
| **滚动触发** | ✅ ScrollTrigger（最佳） | ❌ | ✅ useScroll | ❌ |
| **SVG 变形** | ✅ MorphSVG | ✅ | ✅ | ❌ |
| **3D 变换** | ✅ | ✅ | ✅ 3D transforms | ✅ |
| **手势** | ❌ | ❌ | ✅ drag/hover/tap | ✅ useGesture |
| **Layout 动画** | ❌ | ❌ | ✅ layout（神奇移动） | ✅ |
| **学习曲线** | 中 | 低 | 低 | 中 |
| **许可证** | 免费版 + 付费插件 | MIT | MIT | MIT |
| **社区** | 最大（20年历史） | 活跃 | 最活跃（Vercel） | 活跃 |
| **TypeScript** | ✅ | ✅ | ✅ | ✅ |

## 推荐策略

```
方案汇报（复杂叙事） → GSAP + ScrollTrigger
React 项目（通用） → Motion
轻量独立动画 → anime.js
React + 物理感 → react-spring
动效图形 → mo.js
```

---

# 滚动方案对比

| 维度 | Lenis | locomotive-scroll | AOS | native CSS |
|---|---|---|---|---|
| **⭐ Stars** | 13.8k | 8.8k | 28.1k | — |
| **平滑滚动** | ✅ 核心 | ✅ 核心 | ❌ | ❌（scroll-behavior不够） |
| **视差** | ❌ | ✅ 核心 | ❌ | ❌ |
| **入场动画触发** | ✅ 外部 | ✅ 外部 | ✅ 核心 | ✅ scroll-timeline |
| **大小** | 5KB | 30KB | 28KB | 0 |
| **性能** | 极致（硬件加速） | 优秀 | 良好 | 浏览器原生 |
| **框架集成** | React/Vue 封装 | Vanilla | Vanilla | 原生 |
| **维护状态** | 活跃（2025） | 停更风险 | 稳定 | 永恒 |

### 选型决策

```
需要平滑滚动 → Lenis（强制，已是行业标准）
Lenis + 视差 → locomotive-scroll 或 GSAP ScrollTrigger
需要快速加入场动画 → AOS
```
