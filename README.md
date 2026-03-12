# 🎨 React Rich Animation Skill

> Claude skill for generating rich, interactive animated React components inspired by [ReactBits](https://reactbits.dev).

**123種類以上のアニメーションコンポーネントのパターンを活用し、プロ品質のReactアニメーションを生成するClaudeスキルです。**

---

## ✨ 特徴

- **123種類のコンポーネントカタログ** — ReactBitsの全コンポーネントパターンを網羅
- **4カテゴリ対応** — Animations / Backgrounds / TextAnimations / Components
- **TypeScript & JavaScript** — .tsx / .jsx どちらでも生成可能
- **Tailwind CSS** — ユーティリティクラスベースのスタイリング
- **コピペ即動作** — 依存関係の案内付きで、生成コードをそのまま使える
- **既存プロジェクト対応** — 新規作成だけでなく、既存コードへのアニメーション追加もサポート

## 📦 対応ライブラリ

| ライブラリ | 用途 | サイズ |
|-----------|------|--------|
| Framer Motion | 汎用アニメーション・ジェスチャー | ~35KB |
| GSAP + ScrollTrigger | テキスト・スクロールアニメーション | ~27KB |
| Three.js + R3F | 3Dエフェクト・パーティクル | ~275KB |
| OGL | 軽量WebGL（リボン・流体） | ~30KB |
| @use-gesture + react-spring | ドラッグ・スワイプ操作 | ~30KB |
| CSS/SVG | ゼロ依存のアニメーション | 0KB |

## 🗂️ コンポーネントカタログ

### Animations（29種）
Antigravity, FollowCursor, MagnetLines, BlobCursor, SplashCursor, Ribbons, TextPressure, FuzzyOverlay, Noise, GrainEffect, MorphBlob, LiquidChrome, MagicBalls, DNAHelix, BreathingDots, InfiniteScroll, WaveMotion, ElasticSlider, StackingCards, Crosshair, SmoothParallax, MagneticButton, PixelTrail, NeonGlow, Aurora, ShimmerButton, SwipeCards, RevealOnHover, TrailingCursor

### Backgrounds（36種）
Aurora, Particles, SquaresBackground, LetterGlitch, Hyperspeed, StarBorder, GridLines, ShapeBlur, Waves, Iridescence, GridMotion, Grainient, BallPit, DotGrid, Threads, CanvasReveal, Galaxy, WavyBackground, Ripple, Metaballs, FluidGradient, ParticleVortex, NebulaBg, PlasmaField, GeometricMesh, VoronoiPattern, IsometricGrid, SmokeEffect, FireEffect, RainDrop, SnowFall, MatrixRain, GradientOrbs, AnimatedMesh, LavaLamp, ElectricField

### TextAnimations（23種）
SplitText, BlurText, ShinyText, GradientText, DecryptedText, TrueFocus, RotatingText, GlitchText, ScrollReveal, ScrollVelocity, TextPressure, Typewriter, CountUp, FallingText, FlipText, TextMorph, WavyText, RevealText, ScrambleText, NeonText, StrokeText, ThreeDText, HighlightText

### Components（35種）
TiltCard, SpotlightCard, PixelCard, GlassCard, GooeyNav, Dock, ScrollStack, AnimatedList, Masonry, MagicBento, Stepper, FluidTabs, CardSwiper, FluidGlass, FloatingElements, InteractiveGrid, ParallaxCards, ExpandableCard, MorphingCard, FlipCard, HoverCard, ProgressCard, TimelineCard, KanbanBoard, InfiniteCarousel, AccordionMenu, RadialMenu, BubbleMenu, ContextMenu, NotificationToast, Modal3D, TabBar, Breadcrumb, SearchBar, CommandPalette

---

## 🚀 インストール

### 方法1: Kiro IDEからインストール

Kiro IDEのスキルインストール画面で以下のURLを入力：

```
https://github.com/hiro0211/react-rich-animation-skills/tree/main/react-rich-animation
```

### 方法2: スキルフォルダにコピー（Claude Desktop / Claude Code）

```bash
# Claude Desktopのスキルフォルダにコピー
cp -r react-rich-animation ~/.claude/skills/

# または Claude Codeの場合
cp -r react-rich-animation .claude/skills/
```

### 方法3: Git clone

```bash
git clone https://github.com/YOUR_USERNAME/react-rich-animation.git
cp -r react-rich-animation ~/.claude/skills/
```

### 方法4: セットアップスクリプトで依存関係をインストール

プロジェクトにアニメーションライブラリをインストールする場合：

```bash
# プロジェクトルートで実行
bash ~/.claude/skills/react-rich-animation/scripts/setup_deps.sh --all

# または必要なものだけ
bash ~/.claude/skills/react-rich-animation/scripts/setup_deps.sh --minimal --text
```

**オプション:**
- `--all` — 全ライブラリ（推奨）
- `--minimal` — Framer Motionのみ
- `--text` — GSAP（テキスト・スクロール）
- `--3d` — Three.js + R3F
- `--webgl` — OGL（軽量WebGL）
- `--interaction` — ジェスチャー + Spring

---

## 💬 使い方

スキルをインストールした後、Claudeに以下のように依頼するだけです：

### 新しいコンポーネントを作成

```
パーティクルが浮遊する背景コンポーネントを作って
```

```
マウスに追従するリボンエフェクトを実装して
```

```
文字が1文字ずつフェードインするテキストアニメーションが欲しい
```

```
3Dのチルトカードコンポーネントを作って、ホバーで光るエフェクト付きで
```

### 既存コードにアニメーションを追加

```
このナビゲーションにスムーズなホバーアニメーションを追加して
```

```
このリストにスタガーアニメーションで表示されるようにして
```

```
スクロールすると要素がフェードインするようにして
```

### 具体的なコンポーネント名を指定

```
ReactBitsのAntigravityコンポーネントを作って
```

```
Dockコンポーネント（macOS風のアイコンバー）を実装して
```

---

## 📁 スキル構成

```
react-rich-animation/
├── SKILL.md                              # メインスキルファイル
├── README.md                             # このファイル
├── references/
│   ├── animations.md                     # Animationsカテゴリ（29種）
│   ├── backgrounds.md                    # Backgroundsカテゴリ（36種）
│   ├── text-animations.md                # TextAnimationsカテゴリ（23種）
│   ├── components.md                     # Componentsカテゴリ（35種）
│   ├── framer-motion-patterns.md         # Framer Motion パターン集
│   ├── gsap-patterns.md                  # GSAP + ScrollTrigger パターン集
│   ├── three-fiber-patterns.md           # Three.js + R3F パターン集
│   ├── ogl-webgl-patterns.md             # OGL + WebGL パターン集
│   └── project-setup.md                  # プロジェクトセットアップガイド
├── scripts/
│   └── setup_deps.sh                     # 依存関係セットアップスクリプト
└── evals/
    └── evals.json                        # テストケース
```

## 🎯 生成されるコードの特徴

- **パフォーマンス最適化** — `useMemo`, `useRef`, `requestAnimationFrame`による最適化
- **アクセシビリティ** — `prefers-reduced-motion`対応
- **レスポンシブ** — モバイル・デスクトップ両対応
- **クリーンアップ** — `useEffect`のreturnで確実にリソース解放
- **型安全** — TypeScript型定義付き（TSXの場合）
- **Tailwind統合** — ユーティリティクラスで一貫したスタイリング

---

## 🔧 動作環境

- **Claude Desktop** または **Claude Code**（スキル機能対応版）
- **React 18+**（React 19推奨）
- **Node.js 18+**
- **npm / yarn / pnpm / bun**

## 🤝 コントリビューション

Issue・PRを歓迎します！

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/amazing-animation`)
3. Commit your changes (`git commit -m 'Add amazing animation pattern'`)
4. Push to the branch (`git push origin feature/amazing-animation`)
5. Open a Pull Request

## 📄 ライセンス

MIT License — 自由に使用・改変・再配布できます。

## 📊 ベンチマーク結果

3種のevalテスト（particles-background / split-text-scroll / tilt-card-hover）で、スキル使用時とベースライン（スキル無し）を比較した結果：

| 指標 | スキル使用 | ベースライン | 改善幅 |
|------|-----------|-------------|--------|
| 平均品質スコア | **73.1%** | 55.0% | **+18.1pp** |
| ReactBitsパターン準拠率 | **45.8%** | 25.0% | **+20.8pp** |
| 基本アサーション通過率 | 100% | 100% | ±0 |

主な改善点：ライブラリ選択の正確性、`useMemo`/`forwardRef`/`prefers-reduced-motion`等のベストプラクティス適用率、API設計の充実度（カスタマイズ可能なProps数）。

## 🙏 クレジット

- [ReactBits](https://reactbits.dev) — アニメーションパターンのインスピレーション元
- [Framer Motion](https://motion.dev) / [GSAP](https://gsap.com) / [Three.js](https://threejs.org) / [OGL](https://github.com/oframe/ogl) — アニメーションライブラリ

---

<p align="center">
  Made with ❤️ for the React animation community
</p>
