# 前端美学 — 代码配方速查

## 玻璃态卡片（Glassmorphism）
```css
.glass-card {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 24px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}
```

## 渐变流彩背景
```css
@keyframes gradient-shift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.gradient-hero {
  background: linear-gradient(135deg, #667eea, #764ba2, #f093fb, #667eea);
  background-size: 400% 400%;
  animation: gradient-shift 15s ease infinite;
}
```

## 霓虹发光文字（Cyberpunk）
```css
.neon-text {
  color: #fff;
  text-shadow:
    0 0 7px #fff,
    0 0 10px #fff,
    0 0 21px #fff,
    0 0 42px #0fa,
    0 0 82px #0fa,
    0 0 92px #0fa;
}
```

## Bento Grid 布局
```css
.bento-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 200px;
  gap: 16px;
}
.bento-card {
  border-radius: 24px;
  padding: 24px;
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.1);
  backdrop-filter: blur(12px);
}
.bento-card.large { grid-column: span 2; grid-row: span 2; }
.bento-card.wide { grid-column: span 2; }
.bento-card.tall { grid-row: span 2; }
```

## GSAP 滚动叙事模板
```js
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import Lenis from '@darkroom.engineering/lenis';

gsap.registerPlugin(ScrollTrigger);

// 丝滑滚动
const lenis = new Lenis();
function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }
requestAnimationFrame(raf);

// 滚动触发动画
gsap.utils.toArray('.section').forEach((section, i) => {
  gsap.from(section, {
    opacity: 0,
    y: 80,
    duration: 1,
    scrollTrigger: {
      trigger: section,
      start: 'top 80%',
      end: 'top 20%',
      scrub: 1,
    }
  });
});
```

## react-three-fiber 最小 3D 场景
```jsx
import { Canvas } from '@react-three/fiber';
import { OrbitControls, Environment } from '@react-three/drei';
import { Suspense } from 'react';

function Scene() {
  return (
    <Canvas camera={{ position: [5, 3, 8], fov: 50 }}>
      <Suspense fallback={null}>
        <ambientLight intensity={0.5} />
        <directionalLight position={[10, 10, 5]} intensity={1} />
        <mesh>
          <boxGeometry args={[2, 2, 2]} />
          <meshStandardMaterial color="#667eea" metalness={0.3} roughness={0.4} />
        </mesh>
        <OrbitControls enableDamping />
        <Environment preset="city" />
      </Suspense>
    </Canvas>
  );
}
```

## Motion 页面过渡（React）
```jsx
import { motion, AnimatePresence } from 'motion/react';

function PageTransition({ children }) {
  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={location.pathname}
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: -20 }}
        transition={{ duration: 0.3, ease: 'easeInOut' }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```

## ECharts 方案汇报常用图表
```js
// 地图 + 散点
option = {
  geo: { map: 'china', roam: true },
  series: [{ type: 'scatter', coordinateSystem: 'geo', data: [...] }]
};

// 桑基图（方案流程）
option = {
  series: [{ type: 'sankey', layout: 'none', data: [...], links: [...] }]
};

// 3D 地球
option = {
  globe: { baseTexture: '...', shading: 'realistic' },
  series: [{ type: 'scatter3D', globeIndex: 0, data: [...] }]
};
```
